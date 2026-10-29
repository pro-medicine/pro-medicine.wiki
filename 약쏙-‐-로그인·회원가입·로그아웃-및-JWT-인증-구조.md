# 약쏙 로그인 · 회원가입 · 로그아웃 및 JWT 인증 아키텍처

> 기준: `pro-medicine/pro-medicine`의 `feat/user/#40` 브랜치 코드 확인(2026-10-29). 이 페이지는 현재 코드의 설계와 동작을 설명합니다. **#70 Redis 통합 테스트 및 최종 브라우저 회귀 검증은 진행 중**이며, 실제 운영 배포가 완료되었다는 의미는 아닙니다.
>
> 관련 이슈: [#40 기본 인증](https://github.com/pro-medicine/pro-medicine/issues/40) · [#78 JWT 및 사용자별 DB 연동](https://github.com/pro-medicine/pro-medicine/issues/78) · [#70 Redis Refresh Token](https://github.com/pro-medicine/pro-medicine/issues/70)

## 1. 기능 목적과 적용 범위

약쏙은 사용자마다 복용 영양제, 복용 기록, 친구·지킴이, 프로필, 알림이 다릅니다. 따라서 **로그인 사용자의 신원을 서버에서 확인하고 그 사용자에게 허용된 데이터만 반환**해야 합니다.

인증은 다음 두 단계를 사용합니다.

1. **Access Token (JWT)**: 일반 API에 대한 신원 확인. 짧은 유효기간(15분), `Authorization: Bearer ...` 헤더로 전송.
2. **Refresh Token (랜덤 문자열)**: Access Token 재발급과 로그인 상태 복원. `HttpOnly` 쿠키로만 보관하고 서버 측 Redis에서 세션을 관리.

MySQL은 사용자·비밀번호 해시·서비스 데이터를 영속 저장하고, Redis는 **로그인 유지에 필요한 일시적 세션 상태**를 저장합니다. Redis는 MySQL을 대체하지 않습니다.

### 시스템 구성

```mermaid
flowchart LR
    U[사용자] --> F[React / Vite :5173]
    F -->|회원가입·로그인·재발급·로그아웃| C[Spring Boot AuthController :8080]
    F -->|Authorization: Bearer JWT| S[Spring Security]
    S --> P[도메인별 Controller / Service]
    C --> A[AuthService]
    A --> M[(MySQL: users / auth_demographics)]
    C --> R[RefreshTokenService]
    R --> D[(Redis: Refresh 세션)]
    C --> J[JwtTokenProvider]
    P --> M
```

### 주요 기술 및 책임

| 영역 | 사용 기술/구성 | 책임 |
|---|---|---|
| UI | React + JavaScript + Vite | 회원가입·로그인 폼, 로그인 상태 표시 |
| 로그인 상태 | `frontend/src/App.jsx` | 로그인 사용자 및 화면 분기, 인증 만료 처리 |
| 프런트 인증 API | `frontend/src/auth/authApi.js` | 로그인, 가입, 재발급, 내 정보, 로그아웃 |
| Access Token | `frontend/src/auth/authToken.js` | **메모리 변수** 저장/조회/삭제 |
| API 공통 처리 | `frontend/src/api/client.js` | Bearer 헤더 부착, 401 한 번 재시도 |
| 인증 컨트롤러 | `AuthController` | `/api/v1/auth/**` HTTP 계약과 쿠키 응답 |
| 계정 로직 | `AuthService` | 계정 생성, 자격 증명 검증, 사용자 조회 |
| 비밀번호 | `PasswordHasher` | PBKDF2 해싱 및 검증 |
| JWT | `JwtTokenProvider`, `SecurityConfig` | JWT 발급, 서명·만료·issuer 검증 |
| Refresh | `RefreshTokenService`, `RefreshCookieFactory`, `RefreshOriginGuard` | Redis 세션, 쿠키, 요청 출처 검증 |
| 권한 | `CurrentUserResolver`, 각 Controller | JWT의 `sub` 기준 사용자 식별 및 접근 제한 |

## 2. 회원가입 흐름

### 2.1 화면에서 입력받는 값

`AuthPage.jsx`에서 `name`, `email`, `password`, `age`, `gender`, `termsAgreed`를 입력받습니다. 비밀번호 확인은 **프론트 화면에서 비교**하므로 실제 `SignupRequest` 전송 필드가 아닙니다.

`SignupRequest`의 서버 검증은 다음과 같습니다.

| 필드 | 서버 검증 |
|---|---|
| `email` | 필수, 이메일 형식, 최대 255자 |
| `password` | 필수, 8~72자, 영문/숫자 각 1개 이상 |
| `name` | 필수, 최대 50자; 공백 제거 후 비어 있으면 거부 |
| `age` | 필수, 1~120의 정수 |
| `gender` | `여성`, `남성`, `선택 안 함` 중 하나 |
| `termsAgreed` | 반드시 `true` |

### 2.2 서버 처리 순서

```mermaid
sequenceDiagram
    participant U as 사용자
    participant FE as React AuthPage / authApi
    participant BE as AuthController
    participant SV as AuthService
    participant DB as MySQL
    participant REDIS as Redis

    U->>FE: 입력 및 회원가입 제출
    FE->>BE: POST /api/v1/auth/signup
    BE->>SV: signup(SignupRequest)
    SV->>SV: 입력 검증, 이메일 소문자·공백 정규화
    SV->>DB: 이메일·닉네임 중복 확인
    SV->>SV: PBKDF2 + 랜덤 솔트로 비밀번호 해싱
    SV->>DB: users 생성 + auth_demographics 저장
    DB-->>SV: 신규 userId
    SV-->>BE: UserResponse
    BE->>REDIS: Refresh 세션 발급·저장
    BE->>BE: Access JWT 생성
    BE-->>FE: 201 + 사용자/Access Token + Set-Cookie
    FE->>FE: Access Token 메모리 저장
    FE-->>U: 로그인 상태로 홈 표시
```

`AuthService.signup()`은 `users` 테이블에 계정(이메일, 비밀번호 해시, 닉네임)을 저장하고 `auth_demographics`에 나이·성별을 저장합니다. 트랜잭션 내에서 처리하며 이메일·닉네임 중복을 사전 검증하고, 동시 가입 등 DB 제약 위반 시 별도 오류로 반환합니다.

**비밀번호 저장 방식:** `PasswordHasher`는 Java PBKDF2WithHmacSHA256, 반복 600,000회, 16바이트 랜덤 솔트, 256비트 파생 키를 사용합니다. DB에는 다음 형태의 해시만 저장하며 **원문 비밀번호는 저장하지 않습니다**.

```text
pbkdf2_sha256$600000$<base64-salt>$<base64-hash>
```

회원가입 성공 시 #70 코드에서는 로그인과 마찬가지로 Refresh Token(기본 7일)을 발급하여 자동 로그인 상태가 됩니다. 실패 시 입력 검증(400), 이메일·닉네임 중복(409) 등의 오류가 발생할 수 있습니다.

### 2.3 MySQL ID 생성 주의

`users.user_id`는 엔티티의 IDENTITY 생성 전략과 실제 MySQL의 `AUTO_INCREMENT`가 일치해야 합니다. 로컬 DB에서 이 누락으로 회원가입 실패가 발생했고 수정했습니다([#75](https://github.com/pro-medicine/pro-medicine/issues/75)). **팀 공용 DB·신규 DB에 대한 반영 여부는 별도 확인**해야 합니다.

```sql
-- 변경 SQL 예시. 팀 DB에서는 백업·외래 키 영향 확인 후 적용.
ALTER TABLE users
MODIFY COLUMN user_id BIGINT NOT NULL AUTO_INCREMENT;
```

## 3. 로그인 흐름

사용자는 이메일·비밀번호를 입력하고 `로그인 유지`를 선택할 수 있습니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant FE as React authApi
    participant C as AuthController
    participant A as AuthService
    participant DB as MySQL
    participant R as Redis
    U->>FE: 이메일·비밀번호 로그인
    FE->>C: POST /api/v1/auth/login, credentials: include
    C->>A: login(email, password)
    A->>DB: 이메일로 계정 조회
    A->>A: 비밀번호 해시 검증
    A-->>C: UserResponse
    C->>R: 기존 쿠키 세션 폐기(존재 시), 새 세션 발급
    C-->>FE: 200 AuthResponse + Set-Cookie(HttpOnly)
    FE->>FE: accessToken 메모리 저장
    FE-->>U: 로그인 사용자 화면 표시
```

- 로그인 실패 시 `INVALID_CREDENTIALS`(`U004`, HTTP 401)를 반환합니다. 이메일 존재 여부를 클라이언트에 구분해 드러내지 않습니다.
- `rememberMe=false`는 **Refresh Token 7일**, `true`는 **30일**을 발급합니다. **기본 7일도 영속 쿠키**이며 브라우저 종료 즉시 로그아웃되는 '세션 쿠키'가 아닙니다.
- Refresh Token은 응답 JSON에 포함되지 않습니다. `Set-Cookie` 헤더로만 전달되며 `HttpOnly` 쿠키에 저장됩니다.
- 기존 로그인 상태에서 재로그인하면 전달된 이전 Refresh 쿠키를 서버에서 폐기하고 새 세션을 발급합니다.

### 3.1 인증 성공 응답 형식

```json
{
  "success": true,
  "code": "S000",
  "message": "성공",
  "data": {
    "accessToken": "<JWT-ACCESS-TOKEN>",
    "tokenType": "Bearer",
    "expiresIn": 900,
    "user": {
      "userId": 6,
      "email": "example@example.com",
      "nickname": "사용자",
      "shareIntakeStatus": false,
      "createdAt": "2026-10-29T12:00:00"
    }
  }
}
```

위 값은 **응답 형식을 설명하기 위한 예시**입니다. 실제 토큰·계정 값이 아닙니다. HTTP 응답에는 별도로 `Set-Cookie: yakssok_refresh=...; HttpOnly; Path=/api/v1/auth; ...`가 붙습니다.

## 4. JWT Access Token 구조 및 검증

### 4.1 JWT의 기본 구조

JWT는 `header.payload.signature` 세 부분으로 구성됩니다. 약쏙의 `JwtTokenProvider`는 **HS256(HMAC-SHA256)** 서명을 사용합니다.

| JWT 클레임/설정 | 현재 값/역할 |
|---|---|
| `iss` | `yakssok` — 토큰 발급자 |
| `sub` | 실제 `userId` 문자열 — 사용자 신원 |
| `iat` | 발급 시각 |
| `exp` | 발급 후 15분 |
| 서명 | HS256, 서버의 `JWT_SECRET_BASE64`를 복호화한 비밀키 |

`SecurityConfig`의 `JwtDecoder`는 서명과 만료·issuer를 검증하고, 적합한 JWT를 Spring Security 인증 객체로 구성합니다. 비밀키는 **Base64 디코딩 후 최소 32바이트**여야 합니다.

JWT의 Payload는 암호화된 내용이 아니므로 비밀번호, 주민등록번호, 의료 정보 등 민감한 데이터는 넣지 않습니다. 현재 신원 식별에는 `sub=userId`를 사용합니다.

### 4.2 일반 API 인증 흐름

```mermaid
sequenceDiagram
    participant FE as React / api/client.js
    participant SEC as Spring Security
    participant RES as CurrentUserResolver
    participant API as User/Friend/Intake 등 Controller
    participant DB as MySQL
    FE->>SEC: GET /api/v1/notifications, Authorization: Bearer JWT
    SEC->>SEC: HS256 서명·exp·iss 확인
    alt JWT 유효
      SEC->>RES: JwtAuthenticationToken
      RES-->>API: @CurrentUserId = JWT sub
      API->>DB: 해당 사용자 기준 데이터 조회
      DB-->>API: 조회 결과
      API-->>FE: 200
    else JWT 없음·무효·만료
      SEC-->>FE: 401
    end
```

**중요:** 클라이언트가 보낸 `userId` 쿼리, `X-User-Id` 헤더만으로 사용자를 인증하면 다른 사람의 정보를 볼 수 있습니다. 현재 `CurrentUserResolver`는 `SecurityContextHolder`의 `JwtAuthenticationToken`에서 사용자 ID를 추출합니다. 일부 프런트 코드에 남은 `X-User-Id` 전송은 구형 호환 코드이며 **권한 판정의 근거로 사용하지 않아야 합니다**.

`/api/v1/users/{userId}` 같은 본인 전용 경로는 **요청한 경로 ID와 JWT `sub`가 일치하는지 추가로 확인**합니다.

| 상황 | 기대 HTTP 결과 |
|---|---|
| 본인 JWT로 본인 정보 조회 | 200 |
| JWT 없이 보호 API 호출 | 401 |
| 다른 사용자 ID를 경로에 넣어 본인 전용 API 호출 | 403 |
| 로그인 비밀번호 불일치 | 401 (`U004`) |

### 4.3 Spring Security 공개/보호 경로

현재 `SecurityConfig` 기준:

- `POST /api/v1/auth/signup`, `/login`, `/refresh`, `/logout` — Access JWT 없이 접근 가능. **`/refresh`와 `/logout`은 별도의 쿠키 및 Origin 검사를 수행**.
- `GET /actuator/health` — 공개.
- `GET /api/v1/disposal/**` — 로그인 없이 약국 검색 가능.
- 나머지 API — 기본적으로 JWT 인증 필요. `GET /api/v1/auth/me`도 이에 해당.

`SessionCreationPolicy.STATELESS`를 사용하며 일반 API의 인증에 서버 HTTP 세션(`JSESSIONID`)을 이용하지 않습니다. Refresh Token은 **별도 Redis 세션 상태**로 관리합니다. 전체 CSRF 필터는 비활성화되어 있고, 쿠키 사용 Refresh/Logout에는 컨트롤러의 Origin 검사를 별도로 적용했습니다. 운영 환경 보안 검토가 필요합니다.

## 5. Refresh Token을 통한 자동 로그인 복원

Access Token은 메모리 변수이므로 F5 새로고침 시 초기화됩니다. 이때 브라우저가 보관한 **HttpOnly Refresh 쿠키를 사용하여 Access Token을 새로 발급**받습니다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant F as authApi / App
    participant C as AuthController
    participant R as Redis
    B->>F: 페이지 새로고침
    F->>F: 메모리 Access Token 없음
    F->>C: POST /api/v1/auth/refresh + 쿠키 (credentials: include)
    C->>C: Origin 검증
    C->>R: 기존 토큰 검증 및 원자적 회전
    alt Refresh 유효
      R-->>C: userId, 새 토큰 세션
      C-->>F: 200 + 새 Access Token + 새 HttpOnly 쿠키
      F->>F: Access Token 메모리 저장
      F->>C: GET /api/v1/auth/me + Bearer JWT
      C-->>F: 로그인 사용자 정보
      F-->>B: 로그인 화면 복원
    else Refresh 부재·만료·폐기
      C-->>F: 401 + 쿠키 삭제
      F-->>B: 로그인 화면
    end
```

`authApi.refreshAccessToken()`은 동일 탭의 동시 갱신을 하나의 Promise로 합칩니다(single-flight). 브라우저가 `navigator.locks`를 지원하면 탭 간 갱신도 순서대로 처리하려 시도합니다. 이 부분은 브라우저별·다중 탭 동작을 추가 검증해야 합니다.

일반 Axios API는 401일 때 Refresh를 시도하고 **원래 요청을 최대 1회만 재전송**합니다. 홈의 `fetch` 요청과 알림 SSE도 별도의 갱신 경로가 추가되어 있습니다. Refresh 자체가 실패하면 무한 재시도하지 않도록 구성했습니다.

Refresh 저장/회전 세부 구현과 보안 속성은 [Redis 설정 문서](Redis-Refresh-Token-and-Local-Setup)를 참고하세요.

## 6. 로그아웃 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as React authApi / App
    participant C as AuthController
    participant R as Redis
    U->>F: 로그아웃 클릭
    F->>F: 메모리 Access Token 삭제
    F->>C: POST /api/v1/auth/logout + Refresh 쿠키
    C->>C: Origin 검사
    C->>R: 해당 Refresh 세션 family 폐기
    C-->>F: 200 + Set-Cookie Max-Age=0
    F->>F: 화면·사용자 상태 초기화
    F-->>U: 로그인 화면
```

Refresh가 없는 상태에서도 로그아웃 API는 쿠키 삭제 응답을 만들 수 있습니다. Access JWT가 만료됐더라도 Refresh 쿠키만으로 로그아웃할 수 있도록 `/logout`은 `permitAll`입니다.

**보안상 중요한 제한:** 로그아웃은 Redis Refresh 세션과 브라우저 메모리 토큰을 없앱니다. **이미 발급된 JWT Access Token은 서버에서 별도로 블랙리스트 처리하지 않으므로 최대 남은 15분 동안 유효할 수 있습니다.** 즉시 모든 Access JWT를 취소하려면 추가 설계가 필요합니다.

## 7. 프런트엔드 개발/Mock 모드

실제 인증 호출과 개발용 Mock은 분리되어 있습니다.

```js
const USE_MOCK_AUTH =
  import.meta.env.DEV &&
  import.meta.env.VITE_USE_MOCK_AUTH === "true";
```

- **실제 모드:** MySQL 계정 + Spring Boot JWT + Redis Refresh 사용.
- **Mock 모드:** `mockAuthApi.js`가 로컬 데모 사용자 및 브라우저 저장소를 이용. Redis/실제 인증 API를 사용하지 않음.

실제 JWT/Redis 확인 시 `VITE_USE_MOCK_AUTH=true`가 활성화되지 않았는지 점검하세요. React `App.jsx`는 초기 진입에서 `getCurrentUser()`를 호출하여 인증 상태를 복원합니다.

## 8. 파일 위치

```text
backend/src/main/java/com/ucamp/app/
├── domain/user/controller/AuthController.java
├── domain/user/service/AuthService.java
├── domain/user/security/
│   ├── JwtTokenProvider.java
│   ├── PasswordHasher.java
│   ├── RefreshTokenService.java
│   ├── RefreshCookieFactory.java
│   └── RefreshOriginGuard.java
├── domain/user/dto/
│   ├── SignupRequest.java
│   ├── LoginRequest.java
│   ├── AuthResponse.java
│   └── UserResponse.java
├── global/auth/CurrentUserResolver.java
└── global/security/SecurityConfig.java

frontend/src/
├── App.jsx
├── auth/AuthPage.jsx
├── auth/authApi.js
├── auth/authToken.js
├── auth/mockAuthApi.js
├── api/client.js
├── api/notificationApi.js
└── home/homeApi.js
```

## 9. 참고 문서

- [Redis Refresh Token 설치·관리](Redis-Refresh-Token-and-Local-Setup)
- [인증 API 요청·응답 명세](Authentication-API-Reference)
- [테스트·오류 해결](Auth-Troubleshooting-and-Tests)
- [보안 정책·운영 체크리스트](Security-Policies-and-Roadmap)
- [Spring Security JWT Resource Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
