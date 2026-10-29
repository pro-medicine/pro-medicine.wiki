# 인증 · Redis 테스트 및 문제 해결 가이드

> 작성 기준: 2026-10-29, `feat/user/#40`. 실제 발생한 오류와 **가능한 원인/확인 방법**을 구분하여 기록합니다. #70 Redis 통합 테스트의 최종 성공은 아직 확인되지 않았습니다.

## 1. 권장 실행 순서

```text
1) Git 변경사항 확인 및 백업
2) Redis 실행·PING
3) MySQL 실행
4) IntelliJ Application 환경변수 확인
5) Spring Boot 컴파일·실행
6) React dev 서버 실행
7) 로그인 → 쿠키 → F5 재발급 → 로그아웃 검증
8) 단위 테스트 → 실제 Redis 통합 테스트 → 전체 회귀 테스트
```

터미널/IntelliJ에서 공통으로 사용할 명령어:

```bash
cd ~/Desktop/UCAMP/TeamProject

git branch --show-current
git status
git diff --check

redis-cli ping

cd backend
./gradlew compileJava
```

`compileJava`는 **Java 컴파일만** 검사합니다. 실제 Redis 갱신·브라우저 쿠키까지 검증하려면 별도 테스트가 필요합니다.

## 2. 브라우저 수동 테스트 표

| 순서 | 동작 | Network/결과 기대값 | 결과 기록 |
|---:|---|---|---|
| 1 | 회원가입 | `POST /signup` → 201; MySQL 사용자 저장 | 미확인/확인 |
| 2 | 로그인 | `POST /login` → 200; `Set-Cookie` | 미확인/확인 |
| 3 | 쿠키 | `yakssok_refresh`, HttpOnly, Path 설정 | 미확인/확인 |
| 4 | F5 새로고침 | `POST /refresh` → 200; `GET /me` → 200 | 미확인/확인 |
| 5 | 홈·친구·마이페이지 | 본인 데이터 200, JWT Bearer 요청 | 미확인/확인 |
| 6 | 권한 | 다른 사용자 데이터 → 403; 미인증 → 401 | 미확인/확인 |
| 7 | 로그아웃 | `POST /logout` → 200; 쿠키 만료 | 미확인/확인 |
| 8 | 로그아웃 후 F5 | Refresh 재발급 실패, 로그인 화면 | 미확인/확인 |
| 9 | 토큰 만료 | Access 만료 후 Refresh 및 API 재시도 | 미확인/확인 |
| 10 | 재사용 | 이미 회전된 Refresh 사용 시 401·family 차단 | 미확인/확인 |
| 11 | 다중 탭 | Refresh 동시 요청 및 화면 일관성 | 미확인/확인 |

기능 확인 시 화면만 보지 말고 **Chrome DevTools → Network → Preserve log**에서 인증 요청과 HTTP 상태를 확인합니다. **토큰 원문·쿠키 값은 캡처에 포함하지 않습니다.**

## 3. 증상별 빠른 진단

### A. 로그인했는데 새로고침하면 로그아웃된다

1. #70 코드가 실제로 적용되어 있는지 확인: `AuthController.java`에 `/refresh`, `authApi.js`에 `refreshAccessToken()` 존재.
2. 브라우저 로그인 Network 요청에 `Set-Cookie`가 있는지 확인.
3. `HttpOnly` 쿠키의 이름은 `yakssok_refresh`, Path는 `/api/v1/auth`인지 확인.
4. F5 직후 `/api/v1/auth/refresh` 요청이 발생하는지 확인.
5. 요청 상태가 **200인지, 401인지, 403인지, 500인지** 확인.
6. `VITE_USE_MOCK_AUTH=true`가 활성화됐는지 확인(실제 Redis가 아닌 Mock을 사용할 수 있음).
7. `localhost`와 `127.0.0.1`을 혼용했는지, `VITE_AUTH_API_BASE_URL`·`VITE_API_URL` 설정이 다른 호스트를 향하는지 확인.

### B. `/api/v1/auth/refresh` 401

가능한 원인: 쿠키 부재, 만료, Redis 키 삭제, 잘못된 쿠키, 이전 토큰 재사용 또는 로그아웃 후 폐기. 확인:

```bash
redis-cli ping
redis-cli --scan --pattern 'auth:refresh:*'
```

Redis 키가 존재해도 쿠키에 맞는 **활성 토큰**이 아닐 수 있습니다. 원인 확인을 위해 Refresh 쿠키 값을 외부에 전송하지 마세요.

### C. `/api/v1/auth/refresh` 또는 `/logout` 403

현재 `RefreshOriginGuard`는 요청의 **Origin 헤더가 반드시 존재하고 허용된 Origin과 정확히 일치**해야 합니다.

- 프런트 주소: `http://localhost:5173` 또는 `http://127.0.0.1:5173`.
- 허용 목록: `APP_AUTH_ALLOWED_ORIGINS`.
- CLI/Insomnia: 명시적인 `Origin: http://localhost:5173` 헤더 추가.
- 실제 HTTPS 프런트 배포 시 운영 Origin으로 목록 변경. `*`은 사용하지 않음.

### D. 로그인 요청은 200인데 쿠키가 안 보인다

- `Network → Headers → Response Headers → Set-Cookie` 확인.
- 브라우저 쿠키 저장 거절 이유(DevTools Issues/Network) 확인.
- `credentials: "include"` 사용 여부 확인.
- `Secure=true` + HTTP 환경의 설정 불일치 여부 확인.
- 쿠키 `Path=/api/v1/auth`가 맞는지 확인. **쿠키를 다른 `/api` 경로로 보내지 않는 것이 정상**.
- 같은 호스트를 사용하고 있는지 확인 (`localhost` vs `127.0.0.1`).

### E. Redis `Connection refused` / `PONG`이 나오지 않는다

```bash
brew services list
brew services start redis
redis-cli ping
```

- 로컬 Redis가 꺼져 있는지, 6379 포트를 다른 프로세스가 사용하는지 확인.
- Spring Boot 환경변수 `SPRING_DATA_REDIS_HOST`/`PORT` 확인.
- 브라우저 로그인과 Redis CLI는 **서로 다른 연결**이므로 `PONG`만으로 인증 동작을 확정하지 않음.

### F. `RefreshTokenService.java` 컴파일 오류: `unclosed character literal`

실제로 #70 초기 적용 코드에서 Java Text Block(`"""`) 종료 구문이 누락되어 Lua 스크립트가 Java 코드로 해석되는 문제가 발생했습니다. `ROTATE`, `REVOKE` 텍스트 블록의 마지막이 다음처럼 되어 있는지 확인합니다.

```java
// Lua 문자열 마지막 부분
""", String.class);

// 다른 Lua 스크립트
""", Long.class);
```

수정 후:

```bash
cd backend
./gradlew compileJava
```

현재 GitHub `feat/user/#40`에서 확인한 소스에는 위 종료 구문이 포함되어 있습니다. 로컬 작업본이 다를 수 있으니 직접 확인하세요.

### G. Gradle 85%에서 멈춘 듯 보인다

`RUN_REDIS_TESTS=true ./gradlew test --tests ...` 실행 시 `85% EXECUTING`에서 한동안 진행되지 않는 현상이 보고되었습니다. **해당 출력만으로 Redis 문제가 원인이라고 단정할 수 없습니다.**

1. 별도 터미널에서 `redis-cli ping` 확인.
2. 진행 상태를 `--console=plain --info --stacktrace`로 재실행해 어느 작업에서 기다리는지 확인.
3. `> Task :test` 상태인지 `compileTestJava` 상태인지 구분.
4. 장시간 진행이 없을 때 현재 터미널에서 `Ctrl+C`로 중단한 뒤 로그 확인.

```bash
RUN_REDIS_TESTS=true ./gradlew test \
  --tests 'com.ucamp.app.domain.user.security.RefreshTokenRedisIntegrationTest' \
  --console=plain --info --stacktrace
```

**관찰 기록:** 종료 성공/실패 로그가 확인되지 않았으므로 이 페이지에서 `BUILD SUCCESSFUL`로 표시하지 않습니다.

### H. `Invalid Java installation found ... adoptopenjdk-8.jdk`

Gradle의 설치 JDK 자동 감지 경고입니다. 프로젝트에서 사용해야 하는 것은 **Java 21**입니다. 이 경고 자체가 테스트 정지 원인임이 입증된 것은 아닙니다.

```bash
java -version
./gradlew -version
./gradlew javaToolchains
```

IntelliJ → Project SDK와 **Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JVM**도 확인하세요. 필요하면 더 이상 유효하지 않은 JDK 경로 설정을 정리합니다.

### I. 전체 `./gradlew test`에서 수백 개 실패

이전 실행에서 다수의 테스트가 실패했고 Spring Context 초기화에 `PlaceholderResolutionException`이 나타났습니다. 여러 테스트 실패가 하나의 공통 설정 오류에서 **연쇄 발생했을 가능성**이 있습니다. 이를 전부 Redis나 AI 기능 실패로 단정할 수 없습니다.

- IntelliJ Application Run Configuration의 환경변수가 Gradle 테스트 프로세스에는 전달되지 않았을 수 있습니다.
- `backend/src/test/resources/application.yml`이 메인 설정을 대체하는 상황에서 필수 비밀키 속성이 누락되었는지 확인합니다.
- **정확한 누락 속성 이름은 실제 테스트 XML/스택트레이스에서 확인**해야 합니다.

```bash
cd backend
# 원인 문자열을 테스트 XML에서 찾아 확인
rg -n 'Could not resolve placeholder|PlaceholderResolutionException' \
  build/test-results/test || true

./gradlew test --tests 'com.ucamp.app.ApplicationTests' \
  --console=plain --stacktrace
```

필요한 테스트 환경변수를 안전하게 설정하고, `X-User-Id`를 기대하던 오래된 알림 테스트는 JWT 기반 모의 인증으로 업데이트해야 합니다. **실제 Gradle 전 범위 통과 여부는 아직 확인되지 않았습니다.**

### J. `401` vs `403` 혼동

- `401`: 인증 자체가 없거나 만료·무효.
- `403`: 유효한 JWT지만 타 사용자 데이터 접근, 또는 Refresh/Logout의 Origin 검증 실패.
- 보호 API에서 401이 발생하면 먼저 `Authorization` 헤더와 JWT 만료를 확인하고, 경로 사용자 ID가 다르면 403 예상.

## 4. 테스트 클래스별 용도

| 테스트 파일 | 도구/전제 | 확인 범위 |
|---|---|---|
| `RefreshSecurityUnitTest` | JUnit·Mockito, Redis 불필요 | 쿠키 HttpOnly/Path/만료·Origin 검증 |
| `AuthControllerRefreshTest` | mock 의존성, Redis 불필요 | 로그인 쿠키, 갱신·로그아웃 응답 로직 |
| `RefreshTokenRedisIntegrationTest` | **실제 localhost:6379 Redis**, `RUN_REDIS_TESTS=true` | 토큰 회전·재사용 감지·세션별 폐기 |
| 기존 `ApplicationTests` 등 | Spring Context·테스트 프로필 | 전반적인 애플리케이션 부팅·기능 회귀 |

```bash
cd backend

# 백엔드 컴파일
./gradlew compileJava

# Redis 없이 가능한 테스트
./gradlew test \
  --tests 'com.ucamp.app.domain.user.security.RefreshSecurityUnitTest' \
  --tests 'com.ucamp.app.domain.user.security.AuthControllerRefreshTest' \
  --console=plain

# 실제 Redis 통합 테스트
RUN_REDIS_TESTS=true ./gradlew test \
  --tests 'com.ucamp.app.domain.user.security.RefreshTokenRedisIntegrationTest' \
  --console=plain --info --stacktrace

# 테스트 결과 보기 (작업 종료 후)
open build/reports/tests/test/index.html
```

`build/reports/tests/test/index.html`은 Mac에서 열 수 있는 HTML 테스트 보고서입니다. 테스트가 완료되지 않으면 새로운 보고서가 생성되지 않을 수 있습니다.

## 5. 팀원에게 오류 보고하는 양식

다음은 이슈 코멘트 작성 시 사용하는 템플릿입니다.

```markdown
### 환경
- 브랜치/커밋: feat/user/#40 / <commit SHA>
- Java / Gradle: <버전>
- Redis: `redis-cli ping` 결과 <PONG/실패>
- 실행 주소: http://localhost:5173
- 모드: 실제 로그인 / Mock

### 재현 단계
1. ...
2. ...

### 기대 결과
- ...

### 실제 결과
- HTTP 상태 코드: ...
- Spring Boot 에러 핵심: ...
- Gradle 결과: BUILD SUCCESSFUL / BUILD FAILED / 미완료

### 확인한 사항
- Origin 및 쿠키 속성: ...
- Redis 연결: ...
- 실제 토큰·비밀번호·쿠키 원문은 제외
```

## 6. 관련 문서

- [인증 구조](Login-Signup-Logout-and-JWT)
- [Redis 설치·확인](Redis-Refresh-Token-and-Local-Setup)
- [인증 API 명세](Authentication-API-Reference)
- [보안 및 운영 정책](Security-Policies-and-Roadmap)
