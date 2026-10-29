# Redis 설치 · Spring Boot 연동 · Refresh Token 관리 가이드

> 기준: `feat/user/#40`, 2026-10-29. **Redis 기반 코드가 저장소에 추가된 것은 확인되지만, 로컬 Gradle Redis 통합 테스트가 85%에서 진행 상태를 보이던 문제가 있어 최종 성공은 미확인**입니다. 아래 절차는 설정 및 검증 가이드이지 이미 모든 환경에서 통과한 기록이 아닙니다.
>
> 관련 이슈: [#70](https://github.com/pro-medicine/pro-medicine/issues/70)

## 1. Redis를 도입한 이유

기존 약쏙은 짧은 JWT Access Token을 React 메모리에만 보관해 브라우저 F5 새로고침 시 인증 정보가 없어졌습니다. Access Token을 `localStorage`에 장기간 저장하는 대신, **서버에서 폐기할 수 있는 Refresh Token**을 Redis에 저장하고 브라우저에는 **HttpOnly 쿠키**로 전달합니다.

MySQL과 Redis의 역할은 다음과 같습니다.

| 저장소 | 내용 | 지속성/용도 |
|---|---|---|
| MySQL | 사용자 계정, 비밀번호 해시, 영양제, 복용 기록 등 | 업무 데이터 영속 저장 |
| Redis | Refresh 세션과 토큰의 활성·사용완료 상태 | TTL을 가진 일시적 인증 상태 |
| 브라우저 메모리 | Access Token (JWT) | 탭/페이지 메모리에만 존재, 새로고침 시 초기화 |
| 브라우저 쿠키 | `yakssok_refresh` (HttpOnly) | Access Token 재발급 자격 증명, JavaScript 접근 금지 |

**주의:** 이번 #70 구현은 Redis의 Refresh 관리 기능입니다. Redis 캐시, Pub/Sub 알림, Rate Limiting은 **추가 구현 아이디어**이며 현재 #70만으로 자동 적용되는 기능이 아닙니다.

## 2. 동작 아키텍처

```mermaid
flowchart LR
    F[React 로그인 / 새로고침] -->|POST /api/v1/auth/login·refresh| C[AuthController]
    C --> G[RefreshOriginGuard]
    C --> RF[RefreshTokenService]
    RF --> R[(Redis :6379)]
    C --> CK[RefreshCookieFactory]
    CK -->|Set-Cookie HttpOnly| F
    C --> J[JwtTokenProvider]
    J -->|Access JWT JSON| F
    F -->|Bearer JWT| S[보호 API]
    S --> DB[(MySQL)]
```

현재 `RefreshTokenService`는 **랜덤 48바이트를 Base64URL로 표현한 opaque Refresh Token**을 만듭니다. 서버는 토큰 원문 대신 `SHA-256` 다이제스트를 Redis 키에 사용합니다. 토큰을 회전·폐기할 때 Lua 스크립트로 Redis 작업을 원자적으로 수행합니다.

## 3. macOS에서 Docker 없이 Redis 설치

### 3.1 Homebrew 확인

Mac 기본 Terminal 또는 IntelliJ의 Terminal에서 실행하면 됩니다.

```bash
brew --version
```

Homebrew가 없다면 [공식 설치 안내](https://brew.sh/)에 따라 먼저 설치합니다. Apple Silicon의 Homebrew는 보통 `/opt/homebrew` 아래에, Intel Mac은 `/usr/local` 아래에 있습니다.

### 3.2 설치

```bash
brew install redis
redis-server --version
redis-cli --version
```

### 3.3 서버 시작·종료·상태 확인

```bash
# 로그인 시 자동 실행되는 백그라운드 서비스
brew services start redis

# 서비스 상태
brew services list

# 가장 간단한 접속 확인
redis-cli ping
# 기대 출력: PONG

# 종료 (개발을 멈출 때 필요하다면)
brew services stop redis
```

`redis-cli ping`의 `PONG`은 **Redis 서버가 접속을 받고 있다는 사실만 증명**합니다. Spring Boot의 Redis 연결 및 Refresh API가 정상이라는 의미는 아닙니다.

### 3.4 개발용 직접 실행 (선택)

```bash
redis-server "$(brew --prefix)/etc/redis.conf"
```

직접 실행 방식을 선택하면 해당 프로세스의 실행·종료 방식이 서비스 방식과 다릅니다. `brew services`와 수동 실행을 **동시에 하지 마세요**(기본 포트 6379 충돌 가능).

### 3.5 Windows 팀원 안내

Windows에서는 macOS Homebrew 명령어를 쓰지 않습니다. 프로젝트 전체를 Docker로 전환할 필요는 없지만 **Windows에서 Redis 서버를 사용하려면 Docker/WSL2/별도 개발 Redis 인스턴스 등 팀이 합의한 방식**을 사용해야 합니다. 개발용 Redis를 외부 인터넷에 그대로 공개하지 마세요.

공식 가이드: [Redis 설치 안내](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/).

## 4. Spring Boot 연동 설정

### 4.1 의존성

`backend/build.gradle`에는 이미 다음 의존성이 있습니다.

```gradle
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
```

#70용으로 Redis 의존성을 새로 중복 추가할 필요는 없습니다. **Java 21**과 기존 Spring Boot/Gradle 설정을 유지합니다.

### 4.2 IntelliJ 실행 환경변수

IntelliJ → **Run → Edit Configurations → Application → Environment Variables**에 아래 값을 넣습니다.

```dotenv
# 로컬 Redis
SPRING_DATA_REDIS_HOST=localhost
SPRING_DATA_REDIS_PORT=6379

# 신뢰할 프런트엔드 주소(쉼표 구분, * 와 함께 credentials 사용 금지)
APP_AUTH_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

# HTTP 로컬 개발 설정(운영 HTTPS 배포 시 변경)
APP_AUTH_COOKIE_SECURE=false
APP_AUTH_COOKIE_SAME_SITE=Lax
```

기존 MySQL 접속 정보와 `JWT_SECRET_BASE64` 등은 그대로 유지합니다. 비밀키·DB 암호·실제 개인정보는 Git에 커밋하지 않습니다. JWT 키가 없는 새 환경에서는 **로컬용 새 비밀키**를 만들어 실행 환경변수로 넣습니다.

```bash
# 예시: 로컬에서 안전한 Base64 비밀키 생성(출력은 저장소에 올리지 말 것)
openssl rand -base64 32
```

`SecurityConfig`에서 `JWT_SECRET_BASE64`를 Base64 디코딩하며 **32바이트 이상**이어야 합니다. 기존 토큰을 유지해야 하는 운영 환경에서 임의로 키를 교체하면 기존 JWT가 무효화됩니다.

### 4.3 설정 이름과 동작

| 환경변수 | Spring 속성 | 목적 |
|---|---|---|
| `SPRING_DATA_REDIS_HOST` | `spring.data.redis.host` | Redis 주소 |
| `SPRING_DATA_REDIS_PORT` | `spring.data.redis.port` | Redis 포트 |
| `APP_AUTH_ALLOWED_ORIGINS` | `app.auth.allowed-origins` | CORS 허용 주소, Refresh/Logout Origin 검사 |
| `APP_AUTH_COOKIE_SECURE` | `app.auth.cookie-secure` | 쿠키 Secure 사용 여부 |
| `APP_AUTH_COOKIE_SAME_SITE` | `app.auth.cookie-same-site` | `Strict` / `Lax` / `None` |
| `JWT_SECRET_BASE64` | `JWT_SECRET_BASE64` 직접 참조 | JWT HS256 서명·검증 키 |

**설정 주의:** 현재 `RefreshCookieFactory`는 `SameSite=None`을 사용할 때 `Secure=true`를 필수로 검사합니다. 로컬의 `http://localhost`에서는 기본 `Lax`, `Secure=false`를 사용합니다. 운영은 HTTPS, 적절한 Origin 목록과 쿠키 정책을 별도로 검토해야 합니다.

### 4.4 서버 실행 순서

1. `brew services start redis` → `redis-cli ping`으로 `PONG` 확인.
2. 기존 MySQL 실행 및 연결 확인.
3. IntelliJ 환경변수 확인 후 **Spring Boot Application 재시작**.
4. `frontend/`에서 패키지 매니저로 React 실행: `pnpm dev` (기존 로컬에서 npm을 사용하는 경우 `npm run dev`).
5. `http://localhost:5173`에서 **새로 로그인**하여 Refresh 쿠키를 발급받고 검증.

프런트 개발 서버의 `vite.config.js`는 `/api`를 `http://localhost:8080`으로 프록시합니다. `frontend/.env.local`에 `VITE_AUTH_API_BASE_URL` 또는 `VITE_API_URL`을 따로 설정했다면 **어느 서버/호스트로 호출되는지** 먼저 확인하세요. `localhost`와 `127.0.0.1`은 서로 다른 쿠키 호스트로 취급될 수 있습니다.

## 5. Refresh Token 구조 · 만료 · 저장 방식

### 5.1 Redis 키 구조

`RefreshTokenService.java` 기준:

| Redis 키 | Redis 값 | 의미 |
|---|---|---|
| `auth:refresh:family:<UUID>` | `userId` | 하나의 로그인 세션(토큰 family) |
| `auth:refresh:active:<SHA256(token)>` | family UUID | 현재 사용 가능한 Refresh Token |
| `auth:refresh:spent:<SHA256(token)>` | family UUID | 이미 회전에 사용된 Refresh Token의 재사용 탐지 |

`SHA256(token)`은 Redis 키에 원문 토큰을 그대로 넣지 않기 위한 처리입니다. **Refresh Token은 비밀번호가 아닌 고엔트로피 난수**이므로 이 용도에 적합합니다. Redis 내부 값은 토큰이 아닌 family UUID와 사용자 ID입니다.

### 5.2 유효기간

| 상황 | Refresh TTL | Access TTL |
|---|---:|---:|
| 회원가입 완료 | 7일 | 15분 |
| 로그인, `rememberMe=false` | 7일 | 15분 |
| 로그인, `rememberMe=true` | 30일 | 15분 |
| Refresh 회전 | 최초 로그인 기준 **잔여 TTL 유지** | 새로 15분 |

즉, 새로고침할 때마다 로그인 세션이 무기한 늘어나는 **슬라이딩 만료**가 아닙니다. 로그인 시점 기준 절대 만료입니다.

### 5.3 회전과 재사용 탐지

```mermaid
sequenceDiagram
    participant F as 브라우저
    participant A as AuthController
    participant R as Redis
    F->>A: POST /refresh, 쿠키=Token A
    A->>R: Lua 회전(원자적)
    R->>R: Token A active 삭제·spent 기록
    R->>R: Token B active 기록, 남은 TTL 적용
    R-->>A: userId + 남은 TTL
    A-->>F: 새 JWT + Set-Cookie(Token B)
    Note over F,R: 나중에 Token A를 다시 제출하면
    F->>A: POST /refresh, 재사용된 Token A
    A->>R: spent 상태 확인
    R->>R: 해당 family 폐기
    A-->>F: 401 + 쿠키 삭제
```

사용 완료된 토큰을 재사용하면 해당 **family 자체가 제거**되어 이어지는 정상 토큰도 갱신할 수 없도록 차단합니다. 로그아웃도 해당 family를 무효화합니다. Redis 처리 단계가 원자적이도록 Lua 스크립트를 사용합니다.

다만 네트워크 지연, 복수 탭·기기, 프록시 재시도 등에 의한 **오탐 및 경합 가능성**은 별도 검증해야 합니다. 동일 탭 Promise 합치기와 브라우저 Web Locks 사용이 모든 경합 상황을 해결한다고 단정하면 안 됩니다.

## 6. 쿠키와 CSRF/CORS 설정

`RefreshCookieFactory`의 실제 설정:

| 속성 | 설정 | 설명 |
|---|---|---|
| Name | `yakssok_refresh` | Refresh 자격 증명 |
| HttpOnly | `true` | `document.cookie`로 읽을 수 없음 |
| Secure | 개발 `false`, 운영 HTTPS 시 `true` | HTTPS 전송 제약 |
| SameSite | 기본 `Lax` | 교차 사이트 쿠키 전송 정책 |
| Path | `/api/v1/auth` | 인증 경로에만 전송 |
| Max-Age | 7일/30일 또는 Refresh 잔여 기간 | 만료 시간 |
| 로그아웃 | 동일 이름·Path, `Max-Age=0` | 쿠키 삭제 |

프런트의 로그인·회원가입·갱신·로그아웃 요청은 `credentials: "include"`를 사용합니다. 일반 보호 API는 Bearer JWT를 헤더에 담아 호출합니다. **서버의 CORS 허용 Origin과 프런트 URL이 정확히 일치**해야 합니다.

현재 CSRF 보호는 전체 Spring Security CSRF 필터를 활성화하는 대신 **`RefreshOriginGuard.requireTrustedOrigin()`으로 `/refresh` 및 `/logout`의 `Origin`을 허용 목록과 비교**합니다. Origin이 없거나 신뢰할 수 없는 주소이면 403입니다. 로컬에서 curl/Insomnia로 재발급을 시험할 때도 `Origin: http://localhost:5173` 헤더를 보내야 합니다.

**운영 전 보안 검토:** cross-site 배포 여부, HTTPS, SameSite=None 필요성, CORS 정확성, 추가 CSRF 토큰/Origin 정책, 프록시 뒤의 호스트 구성, 로그의 토큰 노출 여부를 재검토합니다.

## 7. 설치와 저장 상태 확인하기

### 7.1 Redis 자체 점검

```bash
redis-cli ping                # PONG
redis-cli INFO server        # 서버 정보
redis-cli DBSIZE             # 현재 DB 키 수 (전체 키 개수)
```

### 7.2 Refresh 관련 Redis 키 확인(로컬 개발 전용)

로그인 후 다음 명령을 실행하면 생성된 키를 확인할 수 있습니다.

```bash
redis-cli --scan --pattern 'auth:refresh:*'
```

키가 표시되었다고 해서 유효성 검증까지 완료된 것은 아닙니다. 만료는 `TTL` 또는 `PTTL`로 확인할 수 있습니다.

```bash
# 아래 키는 실제 검색 결과 중 하나로 대체하세요.
redis-cli TTL 'auth:refresh:family:<실제-UUID>'
```

**보안:** Redis CLI 결과나 Redis 키·값 전체를 외부 게시물에 그대로 올리지 마세요. 특히 실제 Refresh Token 쿠키 값, JWT, 비밀번호, 사용자 데이터는 공유하면 안 됩니다. 운영 환경에서는 Redis에 인증·접근제어·내부 네트워크 격리가 필요하며 인터넷에 직접 노출하지 않습니다. `FLUSHALL` 등 전체 데이터 삭제 명령은 사용하지 마세요.

### 7.3 브라우저에서 확인

Chrome → DevTools → **Network**와 **Application → Cookies**:

1. **로그인 요청** `POST /api/v1/auth/login`이 성공하는지 확인.
2. 응답 Headers에서 **`Set-Cookie`**와 `HttpOnly`, `Path=/api/v1/auth` 확인. **쿠키 값은 복사·게시하지 않기**.
3. 로그인 성공 후 F5. `POST /api/v1/auth/refresh`와 `GET /api/v1/auth/me`를 확인.
4. 성공하면 사용자 화면 유지. 실패하면 HTTP 상태 코드 및 서버 로그 확인.
5. 로그아웃 후 쿠키가 삭제되고 다시 F5해도 비로그인 상태인지 확인.

주의: 쿠키 저장소의 표시 URL은 브라우저가 접근한 **호스트/프록시 구성**에 따라 다릅니다. Vite 프록시를 사용하면 `localhost:5173`로 요청하는 브라우저에 쿠키가 설정되고, 백엔드에 직접 호출하면 `localhost:8080`의 응답에서 설정됩니다. 쿠키는 **포트가 아닌 호스트·Path·보안 속성**에 따라 매칭됩니다.

## 8. 테스트 명령어

### 8.1 먼저 백엔드 컴파일

```bash
cd backend
./gradlew compileJava
```

### 8.2 로컬 단위 테스트

```bash
./gradlew test \
  --tests 'com.ucamp.app.domain.user.security.RefreshSecurityUnitTest' \
  --tests 'com.ucamp.app.domain.user.security.AuthControllerRefreshTest' \
  --console=plain
```

- `RefreshSecurityUnitTest`: 쿠키 보안 속성·Origin 검증.
- `AuthControllerRefreshTest`: 발급·회전·로그아웃 컨트롤러 동작 (mock 기반).

### 8.3 **실제 Redis** 통합 테스트

```bash
redis-cli ping

RUN_REDIS_TESTS=true ./gradlew test \
  --tests 'com.ucamp.app.domain.user.security.RefreshTokenRedisIntegrationTest' \
  --console=plain --info --stacktrace
```

`RefreshTokenRedisIntegrationTest`는 `localhost:6379`에 직접 연결하고, `@EnabledIfEnvironmentVariable(named="RUN_REDIS_TESTS", matches="true")`로 **명시적으로 켰을 때만 실행**합니다. 주로 `rotateAndDetectReuse`, `logoutRevokesOnlyItsSession`을 확인합니다.

**주의:** 사용자 환경에서 Gradle 85% 표시 이후 테스트 완료 여부가 아직 확인되지 않았습니다. `Invalid Java installation ... adoptopenjdk-8.jdk` 메시지는 보통 자동 감지 경고이며 이 로그만으로 테스트 실패의 직접 원인으로 단정할 수 없습니다. 자세한 조치는 [오류 해결 문서](Auth-Troubleshooting-and-Tests)를 참고하세요.

## 9. 운영 정책 및 현재 한계

- Redis를 재시작하거나 저장된 세션 키가 없어지면 Refresh 재발급이 실패하고 다시 로그인해야 할 수 있습니다.
- Refresh Token을 폐기해도 이미 발급된 **Access JWT는 별도 블랙리스트가 없어서 잔여 15분 동안 유효**할 수 있습니다.
- Access JWT와 Refresh Token은 서로 다른 매체/용도로 다룹니다. Refresh 원문은 응답 JSON·JavaScript 저장소에 남기지 않습니다.
- 서버는 Redis 가용성에 의존합니다. Redis 장애 시 로그인·Refresh 처리가 실패할 수 있으므로 장애 대응 정책이 필요합니다. 특히 현재 회원가입은 MySQL 저장 후 Redis 세션을 발급하므로, Redis 발급 실패 시 응답이 실패하더라도 계정은 이미 생성되었을 수 있습니다. 재시도 전에 DB/중복 계정 여부를 확인하세요.
- `Redis Pub/Sub`, 검색 캐시, 요청 횟수 제한은 **기능 확장 후보**이며 현 #70의 완료 범위가 아닙니다.

## 10. 관련 문서 및 공식 자료

- [로그인·회원가입·JWT 전체 구조](Login-Signup-Logout-and-JWT)
- [인증 API 명세](Authentication-API-Reference)
- [인증 테스트·문제 해결](Auth-Troubleshooting-and-Tests)
- [보안 점검 목록](Security-Policies-and-Roadmap)
- [Redis 공식 macOS 설치 안내](https://redis.io/docs/latest/install/install-redis/install-redis-on-mac-os/)
- [Redis 설치 플랫폼 안내](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
