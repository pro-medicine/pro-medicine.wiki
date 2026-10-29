# 인증 보안 정책 · 배포 점검 · 향후 개선 과제

> 기준: `feat/user/#40`, 2026-10-29. 이 문서는 **현재 코드로 확인되는 정책**과 **운영 전 해야 할 개선**을 구분합니다. 팀 내부 보안 검토용이며 외부 보안 인증이나 운영 검증 완료를 의미하지 않습니다.

## 1. 핵심 보안 정책 요약

| 분야 | 현재 구현·정책 | 주의사항 |
|---|---|---|
| 비밀번호 | PBKDF2-HMAC-SHA256, 솔트, 600,000회 | 원문 저장/응답 금지 |
| Access JWT | HS256, `iss=yakssok`, `sub=userId`, 15분 | 발급 후 즉시 강제 무효화 기능 없음 |
| 프런트 Access 저장 | 모듈 메모리 변수 | localStorage/sessionStorage에 이동하지 않음 |
| Refresh Token | 48바이트 안전 난수, Redis 토큰 해시 키 | 원문은 쿠키에서만 전달 |
| Refresh TTL | 7일, 로그인 유지 선택 시 30일 | **미선택도 7일 지속 로그인** |
| Refresh 보관 | `HttpOnly` + `/api/v1/auth` Path 쿠키 | 운영 HTTPS에서 Secure 설정 필요 |
| Refresh 재사용 | Lua로 원자 회전, 재사용 시 family 폐기 | 다중 탭·경합 검증 필요 |
| 로그아웃 | Refresh family 폐기 및 쿠키 삭제 | 기존 Access JWT는 남은 수명 동안 유효 가능 |
| CSRF | Refresh/Logout에 Origin allowlist 검사 | Security CSRF 필터 전체 비활성화 상태, 운영 검토 필요 |
| 사용자 ID | JWT `sub`, `@CurrentUserId` | 경로 ID 자원 접근 시 본인 여부 별도 검증 |

## 2. 프런트엔드 저장소 사용 원칙

- `accessToken`: `authToken.js` 모듈 메모리에만 저장.
- `refreshToken`: JavaScript에서 `document.cookie`로 읽을 수 없는 HttpOnly 쿠키. **응답 JSON에 포함하지 않음**.
- `.env.local`은 Git에 업로드하지 않음.
- Mock 인증(`mockAuthApi.js`)은 개발 중에만 사용하며 실제 보안 인증이 아님. Mock은 `sessionStorage`/`localStorage`를 사용할 수 있으므로 실제 모드와 혼동 금지.
- 인증 관련 오류를 로그로 남길 때 **Bearer JWT, 쿠키 헤더, 비밀번호, 개인 건강정보를 마스킹**.

## 3. Spring Security 접근 제어

- `/api/v1/auth/login`, `/signup`, `/refresh`, `/logout`는 Access JWT 없이 호출 가능.
- `/refresh`·`/logout`는 해당 경로 컨트롤러에서 Origin 및 Refresh 쿠키 처리.
- `/api/v1/disposal/**` GET은 공개 조회.
- 나머지 API는 기본적으로 JWT 인증 필요.
- JWT `sub`를 신뢰 가능한 사용자 식별자로 사용; 사용자 요청 파라미터나 `X-User-Id`를 권한 근거로 사용하지 않음.
- 사용자 데이터 조회·수정 API는 **리소스 소유자와 JWT ID의 일치 여부**를 확인해야 함.

**추가 점검:** AI 추천/설문 일부 엔드포인트는 비회원 흐름이나 responseId·recommendationId를 사용합니다. 기존의 의도된 비회원 기능을 깨지 않으면서, 추측 가능한 ID를 통한 다른 사용자의 데이터 접근 가능성을 별도 리뷰해야 합니다(담당자 협의 필요).

## 4. CORS · SameSite · Origin 운영 체크

로컬 개발은 `localhost:5173` ↔ `localhost:8080`이며, Vite `/api` 프록시도 사용할 수 있습니다. `SecurityConfig`는 정확한 Origin 목록과 `allowCredentials(true)`를 사용합니다.

**중요 차이**

- **Origin**: 프로토콜 + 호스트 + 포트 조합. `localhost:5173`와 `localhost:8080`은 다른 Origin.
- **Site / SameSite**: 포트가 달라도 같은 사이트가 될 수 있음. `localhost`와 `127.0.0.1`은 호스트가 다르므로 쿠키 확인 시 혼용하지 않는 것이 좋음.
- `SameSite=None`을 설정하면 현재 `RefreshCookieFactory`는 `Secure=true`를 필수로 요구.
- `Origin` 헤더 검사만으로 모든 CSRF 위험이 자동 제거된다고 가정하지 않음. HTTPS, 서버 프록시, 필요 시 CSRF 토큰·추가 Fetch Metadata 정책 등을 함께 평가.

### 운영 변경 시 확인할 항목

- [ ] 프런트/백엔드 실제 HTTPS 도메인 확정.
- [ ] `APP_AUTH_ALLOWED_ORIGINS`를 실제 신뢰 도메인으로 제한(와일드카드 금지).
- [ ] `APP_AUTH_COOKIE_SECURE=true` 사용.
- [ ] 배포 구조에 맞게 `APP_AUTH_COOKIE_SAME_SITE` 선택·브라우저 확인.
- [ ] 쿠키 Domain/Path 필요성 및 reverse proxy 경로 검토.
- [ ] HTTPS 강제, HSTS, XSS 방어(CSP 등)와 로그 민감정보 제거 검토.
- [ ] 세션 만료·토큰 회전·다중 탭·서버 재시작 회귀 테스트.
- [ ] Redis 외부 접근 금지, 접근 제어·보안 연결·백업/복구 정책 검토.
- [ ] `JWT_SECRET_BASE64` 및 DB 자격증명은 보안 저장소/환경변수로 관리.

## 5. 로그아웃의 의미 및 한계

#70의 로그아웃은 Refresh Token의 재발급 권한을 없애고 브라우저의 메모리 Access Token을 지웁니다. **JWT 검증은 기본적으로 Stateless**이므로 이미 다른 곳에 복사된 Access JWT를 서버가 직접 회수하지 못합니다. Access JWT는 만료까지 최대 15분 남아 있을 수 있습니다.

향후 요구에 따라 다음 중 하나를 검토할 수 있습니다.

- 토큰 만료 시간을 더 짧게 설정.
- 중요 보안 이벤트(비밀번호 변경, 계정 탈퇴) 시 `tokenVersion`/사용자 상태 조회 등 추가 보호.
- Redis의 Access Token JTI 블랙리스트 또는 서버 재검증(추가 상태 조회 비용 발생).

현재 기능을 **'로그아웃 시 모든 기기에서 모든 Access Token 즉시 무효화'**라고 문서화하면 부정확합니다.

## 6. 개발 이슈와 검증 상태

| 이슈 | 현재 문서화 상태 | 완료 판정 시 주의 |
|---|---|---|
| [#40](https://github.com/pro-medicine/pro-medicine/issues/40) | 회원가입·로그인·로그아웃 기본 기능 구현 | 화면과 API 회귀 확인 |
| [#78](https://github.com/pro-medicine/pro-medicine/issues/78) | JWT 사용자별 권한 수동 검증 진행/주요 기능 확인 | 전체 Gradle 테스트 통과를 의미하지 않음 |
| [#75](https://github.com/pro-medicine/pro-medicine/issues/75) | 로컬 users PK AUTO_INCREMENT 수정 | 팀 공통 DB/마이그레이션 확인 |
| [#69](https://github.com/pro-medicine/pro-medicine/issues/69) | 이전 CSRF 오류 코드 정리 | 쿠키 CSRF 대응은 #70 별도 |
| [#70](https://github.com/pro-medicine/pro-medicine/issues/70) | Redis Refresh Token 코드 추가·테스트 중 | 재발급·다중 탭·로그아웃 실제 검증 필요 |

## 7. 추가 개선 제안 (별도 이슈 권장)

### 우선순위 높음

1. **인증 통합 테스트와 CI 안정화:** JWT 키 테스트 설정, Spring Context 초기화 실패 조사, 변경된 인증 흐름에 맞춘 오래된 테스트 업데이트.
2. **#70 브라우저/E2E 테스트:** 로그인·F5·쿠키 속성·만료·회전·재사용·로그아웃·멀티탭.
3. **로그인 무차별 대입 방어:** 이메일/IP 별 Rate Limit, 실패 횟수 보호, 모니터링. Redis 카운터를 사용할 수 있으나 별도 구현 필요.
4. **운영 환경 HTTPS/CORS/CSRF 설정:** 배포 주소에 따른 `Secure`, `SameSite`, Origin, 프록시 및 보안 헤더 점검.

### 기능 확장 후보

- **Redis 캐시:** 검색 결과 또는 변하지 않는 상품 정보에 TTL 캐시. 약국 위치·영업시간은 정보 갱신 주기를 고려해야 하며 사용자별 개인정보 캐시 키 구분.
- **Redis Pub/Sub 또는 Streams:** 여러 서버 인스턴스의 SSE 알림 이벤트 전달. Pub/Sub만으로는 전달 보장/영구 저장이 없으므로 MySQL에 알림 기록 보관.
- **AI 추천 중복 요청 제어:** 요청 제한, 안전한 캐싱 키, 건강정보 보안 검토.
- **세션 관리 화면:** 사용자 기기별 로그인 세션 목록·개별 원격 로그아웃 등(기기 정보 수집에 따른 개인정보 정책도 필요).

**현재 구현과 구분:** 위 후보들은 Redis를 설치했다고 자동 활성화되는 기능이 아닙니다.

## 8. 참고 자료

- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)
- [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [로그인·JWT 아키텍처](Login-Signup-Logout-and-JWT)
- [Redis 로컬 개발 환경](Redis-Refresh-Token-and-Local-Setup)
