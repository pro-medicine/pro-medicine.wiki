# 인증 API 명세 — 회원가입 · 로그인 · 사용자 조회 · 갱신 · 로그아웃

> 기준 브랜치 `feat/user/#40` (2026-10-29) · Base path: `/api/v1/auth` · 실서버/로컬 최종 통합 검증 여부는 [테스트 문서](Auth-Troubleshooting-and-Tests) 참고.

## 1. 공통 규칙

- 로컬 백엔드: `http://localhost:8080`.
- 로컬 프런트엔드: `http://localhost:5173`. Vite 프록시 설정이 있으면 브라우저 요청은 `/api` 상대 경로를 사용 가능.
- 성공/실패 응답은 대부분 `ApiResponse`로 감쌉니다.
- 인증 응답은 `Cache-Control: no-store`를 설정합니다.
- 보호된 API는 `Authorization: Bearer <ACCESS_JWT>`를 요구합니다.
- Refresh Token은 **JSON 본문에 포함되지 않음**. `Set-Cookie: yakssok_refresh=...` 헤더로 교환합니다.
- `/refresh`, `/logout`은 쿠키로 인증·세션 관리하며 요청 `Origin`이 허용 목록에 있어야 합니다. CLI에서도 Origin 헤더 필요.

### 성공 응답 형식

```json
{
  "success": true,
  "code": "S000",
  "message": "성공",
  "data": {}
}
```

### 실패 응답 예시

```json
{
  "success": false,
  "code": "E003",
  "message": "인증이 필요합니다."
}
```

`ApiResponse`는 null 필드를 제외하므로 `data`가 없을 수 있습니다.

## 2. API 한눈에 보기

| 메서드 | 경로 | Access JWT 필요 | Refresh 쿠키 사용 | 주요 결과 |
|---|---|---|---|---|
| POST | `/api/v1/auth/signup` | 아니오 | 기존 쿠키가 있으면 폐기 | `201`, Access JWT + 새 쿠키 |
| POST | `/api/v1/auth/login` | 아니오 | 기존 쿠키가 있으면 폐기 | `200`, Access JWT + 새 쿠키 |
| GET | `/api/v1/auth/me` | **예** | 아니오 | `200`, 내 사용자 정보 |
| POST | `/api/v1/auth/refresh` | 아니오 | **필수** | `200`, 새 Access JWT + 회전된 쿠키 |
| POST | `/api/v1/auth/logout` | 아니오 | 있으면 폐기 | `200`, 쿠키 삭제 |

## 3. 회원가입 — POST `/api/v1/auth/signup`

**요청 예시** (가상의 정보만 사용):

```http
POST /api/v1/auth/signup
Content-Type: application/json

{
  "name": "예시회원",
  "email": "demo@example.com",
  "password": "Example1234",
  "age": 26,
  "gender": "선택 안 함",
  "termsAgreed": true
}
```

**서버 수행:** 입력 검증 → 이메일/닉네임 중복 확인 → PBKDF2 해시 → MySQL `users`·`auth_demographics` 저장 → Refresh 7일 발급 및 Redis 저장 → Access JWT 발급.

**성공:** `HTTP 201 Created`, `data.accessToken`, `data.tokenType="Bearer"`, `data.expiresIn=900`, `data.user`, `Set-Cookie`.

**주요 오류:** 400 `E002` 잘못된 입력, 409 `U003` 이메일 중복, 409 `U002` 닉네임 중복, 409 `U006` 중복 저장 충돌 등. DB 스키마가 맞지 않으면 서버 오류가 발생할 수 있습니다.

## 4. 로그인 — POST `/api/v1/auth/login`

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "demo@example.com",
  "password": "Example1234",
  "rememberMe": true
}
```

- `rememberMe=false` → Refresh 7일.
- `rememberMe=true` → Refresh 30일.
- 비밀번호는 DB의 PBKDF2 해시와 비교합니다.
- 성공하면 **HTTP 200**과 Access Token/사용자 정보, Refresh 쿠키를 반환합니다.
- 이메일 또는 비밀번호 불일치 → HTTP 401, `U004`.

**프런트 호출:** `authApi.login(data)`는 `credentials: "include"`로 요청해 쿠키를 저장하고, 반환된 Access Token만 메모리에 보관합니다.

## 5. 내 정보 — GET `/api/v1/auth/me`

```http
GET /api/v1/auth/me
Authorization: Bearer <ACCESS_JWT>
```

- JWT의 `sub`에서 `userId`를 읽어 MySQL 사용자 정보를 조회합니다.
- 쿠키만으로 `/me` 호출이 인증되지는 않습니다. 새로고침 직후에는 **`/refresh`를 먼저 호출해야** 합니다.
- JWT 누락·만료·서명 오류 → 401.

응답 사용자 데이터 필드:

| 필드 | 설명 |
|---|---|
| `userId` | 로그인 사용자 PK |
| `email` | 이메일 |
| `nickname` | 닉네임 |
| `shareIntakeStatus` | 복용 상태 공유 여부 |
| `createdAt` | 가입 시각 |

**비밀번호와 비밀번호 해시를 응답하지 않습니다.**

## 6. 갱신 — POST `/api/v1/auth/refresh`

```http
POST /api/v1/auth/refresh
Origin: http://localhost:5173
Cookie: yakssok_refresh=<HTTPONLY_COOKIE>
```

- Access JWT는 필요하지 않습니다.
- HTTP 요청의 `Origin`이 서버 허용 목록에 포함되어야 합니다.
- 서버는 Refresh Token의 **SHA-256 다이제스트로 Redis 상태를 조회**하고 회전합니다.
- 유효하면 기존 토큰을 사용완료 처리하고 새 Refresh를 쿠키에 설정하며, `AuthResponse` 형식의 새 Access JWT/사용자 정보를 응답합니다.
- 토큰 없음·만료·무효·재사용 → 401 + 브라우저 쿠키 제거 응답.
- Origin 누락/불일치 → 403 (`E004`).

프런트는 `authApi.refreshAccessToken()`을 사용합니다. 동시 요청 합치기/재시도 한도는 [설계 문서](Login-Signup-Logout-and-JWT) 참고.

## 7. 로그아웃 — POST `/api/v1/auth/logout`

```http
POST /api/v1/auth/logout
Origin: http://localhost:5173
Cookie: yakssok_refresh=<HTTPONLY_COOKIE>
```

- Access JWT가 없어도 요청 가능합니다.
- Origin 검증 후 Redis의 해당 토큰 family를 폐기합니다.
- `Set-Cookie`로 같은 이름·Path의 쿠키를 `Max-Age=0`으로 제거합니다.
- 성공 시 HTTP 200, `ApiResponse.success(null)`.
- 프런트는 Access Token을 메모리에서 즉시 제거하고 로그인 화면으로 돌아갑니다.
- 기존 Access JWT 자체를 서버에서 즉시 무효화하는 기능은 **없습니다**. 남은 만료 시간 동안 유효할 수 있습니다.

## 8. cURL을 이용한 로컬 확인

**아래는 호출 방법 예시입니다. 실제 계정 정보·토큰·쿠키를 Wiki나 채팅에 붙여넣지 마세요.**

### 8.1 로그인 및 쿠키 파일 저장

```bash
# 로컬 테스트 전용 계정으로 실행
curl -i -c /tmp/yakssok-cookiejar.txt \
  -H 'Content-Type: application/json' \
  -H 'Origin: http://localhost:5173' \
  -d '{"email":"demo@example.com","password":"Example1234","rememberMe":false}' \
  http://localhost:8080/api/v1/auth/login
```

`-i`는 쿠키와 JWT가 포함된 HTTP 응답을 터미널에 출력하므로 **로그·스크린샷 공유에 주의**하세요.

### 8.2 Refresh 회전 확인

```bash
curl -i -b /tmp/yakssok-cookiejar.txt -c /tmp/yakssok-cookiejar.txt \
  -X POST -H 'Origin: http://localhost:5173' \
  http://localhost:8080/api/v1/auth/refresh
```

`-c`로 갱신된 쿠키를 다시 파일에 저장합니다. **같은 예전 쿠키를 다시 재생하면 재사용 감지로 세션이 폐기될 수 있습니다.**

### 8.3 로그아웃 및 확인

```bash
curl -i -b /tmp/yakssok-cookiejar.txt -c /tmp/yakssok-cookiejar.txt \
  -X POST -H 'Origin: http://localhost:5173' \
  http://localhost:8080/api/v1/auth/logout

# 사용 후 로컬 쿠키 파일 삭제
rm -f /tmp/yakssok-cookiejar.txt
```

일반 사용자 화면 검증은 **Chrome Network → login, refresh, me, logout** 순서로 진행하는 것이 더 쉽습니다.

## 9. 일반 보호 API의 권한 확인 예시

| API | 사용자 식별 | 권한 규칙 |
|---|---|---|
| GET `/api/v1/users/{userId}` | URL ID + JWT `sub` | 서로 다르면 403 |
| PATCH `/api/v1/users/{userId}/nickname` | URL ID + JWT `sub` | 서로 다르면 403 |
| GET `/api/v1/friends` | `@CurrentUserId` | JWT 로그인 사용자 기준 |
| GET `/api/v1/intakes/stats` | `@CurrentUserId` | JWT 로그인 사용자 기준 |
| GET `/api/v1/notifications/unread-count` | `@CurrentUserId` | JWT 로그인 사용자 기준 |
| GET `/api/v1/notifications/subscribe` | JWT `sub` | Bearer JWT를 가진 SSE fetch 구독 |

`X-User-Id`나 쿼리 `userId`는 신뢰할 수 있는 인증 수단이 아닙니다. JWT `sub`와 요청 자원에 대한 권한 검사를 서버에서 수행합니다. 이슈 [#78](https://github.com/pro-medicine/pro-medicine/issues/78) 참고.

## 10. 오류 코드 및 대응

| HTTP | 코드 | 대표 상황 | 조치 |
|---:|---|---|---|
| 400 | `E002` | 잘못된 회원가입 입력 | 필수·형식·범위 검증 |
| 401 | `U004` | 이메일·비밀번호 불일치 | 자격 증명 재확인 |
| 401 | `E003` | JWT 없음 또는 Refresh 만료·무효 | 새로 로그인 |
| 403 | `E004` | 타 사용자 데이터 또는 잘못된 Origin | JWT ID/Origin 점검 |
| 409 | `U002` / `U003` / `U006` | 계정 중복 | 기존 계정 여부 확인 |
| 500 | `E001` 등 | 서버 내부 오류 | Spring Boot·Redis·MySQL 로그 확인 |

참고: Spring Security의 인증 필터가 반환하는 401 응답은 컨트롤러 `ApiResponse` 구조와 다를 수 있으므로 **HTTP 상태 코드를 우선 확인**합니다.

## 11. 다른 페이지

- [JWT 인증 전체 구조](Login-Signup-Logout-and-JWT)
- [Redis 설치 및 내부 저장 구조](Redis-Refresh-Token-and-Local-Setup)
- [문제 해결과 테스트](Auth-Troubleshooting-and-Tests)
