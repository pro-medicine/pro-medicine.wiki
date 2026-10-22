# 🗺️ 약쏙 — 카카오맵 API 사용 및 환경설정 가이드

## 1. 개요

약쏙 프로젝트의 폐의약품 지도 기능에서는 카카오맵 API를 사용하여 약국 위치를 검색하고 지도에 표시합니다.

### 사용 기술

| 구분 | 기술 | 용도 |
|---|---|---|
| Backend | Spring Boot | 카카오 REST API 호출 |
| Frontend | React + JavaScript(JSX) | 카카오맵 지도 및 마커 표시 |
| Kakao Local REST API | 장소 검색 | 약국 이름, 주소, 전화번호, 좌표 조회 |
| Kakao Maps JavaScript SDK | 지도 API | 지도 표시, 마커 및 클릭 이벤트 |

**현재 구현 기능**
- 지역명 및 키워드 기반 약국 검색
- 약국 카테고리(`PM9`) 필터 적용
- 검색 결과 최대 15개 표시
- 카카오 지도에 약국 마커 표시
- 약국 클릭 시 상세정보 확인
- 약국 목록 내부 스크롤

**미구현 기능**
- 사용자 현재 위치 GPS 조회
- 현재 위치 기준 주변 약국 검색
- 검색 반경 설정 (500m / 1km / 2km / 3km)
- 약국까지의 거리 표시

---

## 2. 카카오 API 키 정보

### 2.1 프로젝트 공통 키 관리

**카카오 개발자 콘솔**

https://developers.kakao.com/console/app

| 구분 | 정보 |
|---|---|
| 카카오 앱 이름 | `[약쏙 프로젝트 앱 이름 입력]` |
| 앱 관리자 | `[담당자 입력]` |
| REST API 키 | 팀 보안 저장소에서 확인 |
| JavaScript 키 | 팀 보안 저장소 또는 개발자 콘솔에서 확인 |
| 팀 키 공유 위치 | `[비공개 비밀 공유 링크 입력]` |

### 2.2 REST API 키

**용도:** Spring Boot 서버에서 카카오 장소 검색 API 호출

```text
환경변수명: KAKAO_REST_API_KEY
키 종류: REST API 키
실제 키값: 팀 보안 저장소에서 확인
```

실제 키값은 GitHub Wiki에 기록하지 않습니다.

### 2.3 JavaScript 키

**용도:** React에서 카카오 지도 JavaScript SDK 로딩

```text
환경변수명: VITE_KAKAO_JAVASCRIPT_KEY
키 종류: JavaScript 키
실제 키값: 팀 보안 저장소 또는 카카오 개발자 콘솔에서 확인
```

JavaScript 키는 브라우저에서 사용되는 키이므로 서버 전용 REST API 키와 구분해야 합니다.

**주의사항**
- REST API 키와 JavaScript 키는 서로 다릅니다.
- JavaScript SDK에 REST API 키를 입력하면 안 됩니다.
- 실제 키값을 GitHub Issue, PR, Wiki 또는 소스 코드에 직접 작성하지 않습니다.
- 팀원은 공유된 키를 자신의 로컬 환경변수에 등록합니다.

---

## 3. 카카오 개발자 콘솔 설정

### 3.1 카카오맵 활성화

1. [Kakao Developers](https://developers.kakao.com/) 접속
2. 팀 프로젝트에서 사용하는 애플리케이션 선택
3. `카카오맵 → 사용 설정` 이동
4. 사용 상태를 `ON`으로 설정

카카오맵 API 이용 권한 및 쿼터 정책은 해당 앱의 설정에서 확인해야 합니다.

### 3.2 JavaScript SDK 허용 도메인 등록

카카오 개발자 콘솔에서 다음 경로로 이동합니다.

`앱 → 플랫폼 키 → JavaScript 키 → JavaScript SDK 도메인`

등록할 로컬 주소:

```text
http://localhost:5173
http://127.0.0.1:5173
```

Vite가 다른 포트에서 실행된다면 해당 포트의 주소도 등록해야 합니다.

**중요:** JavaScript SDK 도메인은 카카오맵 스크립트를 실행하는 프론트엔드 주소입니다. Spring Boot 서버 주소인 `localhost:8080`과 혼동하지 않도록 합니다.

---

## 4. 프론트엔드 환경설정

### 4.1 환경변수 파일 생성

프로젝트의 다음 위치에 `.env.local` 파일을 생성합니다.

```text
TeamProject/
└── frontend/
    ├── .env.local
    ├── package.json
    └── src/
```

### 4.2 API 키 등록

`frontend/.env.local`

```env
VITE_KAKAO_JAVASCRIPT_KEY=발급받은_JavaScript_키
VITE_API_BASE_URL=http://localhost:8080
```

**설정 주의사항**
- 실제 키값만 입력합니다.
- `KakaoAK` 또는 `Authorization:` 문자열을 붙이지 않습니다.
- `.env.local` 파일은 Git에 업로드하지 않습니다.
- `.env.local`을 수정한 후에는 `pnpm dev` 서버를 재시작해야 합니다.

---

## 5. 백엔드 환경설정

### 5.1 application.yml 설정

다음 파일에서 카카오 API 키 설정을 확인합니다.

```text
backend/src/main/resources/application.yml
```

해당 파일에 아래 설정이 포함되어 있어야 합니다.

```yaml
kakao:
  rest-api-key: ${KAKAO_REST_API_KEY}
```

이 설정은 코드에 API 키를 직접 입력하지 않고, IntelliJ에 등록된 환경변수 값을 가져오기 위한 설정입니다.

기존 MySQL 및 Spring Boot 설정은 유지합니다.

### 5.2 IntelliJ 환경변수 등록

**IntelliJ IDEA 한글 버전**

1. `실행 → 구성 편집` 선택
2. Spring Boot `Application` 실행 구성 선택
3. `환경 변수` 항목 선택
4. 아래 변수 등록
5. `적용 → 확인`
6. Spring Boot 서버 재시작

환경변수:

```text
KAKAO_REST_API_KEY=발급받은_REST_API_키
```

기존 MySQL 환경변수도 설정되어 있어야 합니다.

```text
MYSQL_URL=본인_DB_연결주소
MYSQL_USERNAME=본인_DB_계정
MYSQL_PASSWORD=본인_DB_비밀번호
```

REST API 요청 시 인증 헤더는 `DisposalService.java`에서 자동으로 생성합니다.

```java
.defaultHeader(HttpHeaders.AUTHORIZATION, "KakaoAK " + kakaoRestApiKey)
```

따라서 IntelliJ 환경변수에는 `KakaoAK`를 붙이지 않습니다.

---

## 6. 프로젝트 실행 방법

### 6.1 Backend 실행

IntelliJ IDEA에서 다음 파일을 실행합니다.

```text
backend/src/main/java/com/ucamp/app/Application.java
```

정상 실행 포트:

```text
http://localhost:8080
```

### 6.2 Frontend 실행

IntelliJ 또는 VS Code 터미널에서 다음 명령어를 실행합니다.

```bash
cd frontend
pnpm install
pnpm dev
```

정상 실행 주소:

```text
http://localhost:5173
```

브라우저에서 접속한 뒤 **폐의약품 탭**을 선택합니다.

지도, 약국 목록, 약국 마커가 정상적으로 표시되는지 확인합니다.

---

## 7. 카카오 API 테스트 방법

### 7.1 약국 검색 API

**Method:** `GET`

**Endpoint:**

```http
GET /api/v1/disposal/places
```

**요청 파라미터**

| 파라미터 | 타입 | 설명 |
|---|---|---|
| `query` | String | 지역명 또는 약국 검색어 (필수, 1~100자) |

**테스트 URL**

```text
http://localhost:8080/api/v1/disposal/places?query=강남역%20약국
```

**정상 응답 예시**

```json
{
  "success": true,
  "code": "S000",
  "message": "성공",
  "data": {
    "documents": [
      {
        "id": "1812748867",
        "place_name": "강남스퀘어약국",
        "address_name": "서울 강남구 역삼동 821",
        "road_address_name": "서울 강남구 테헤란로 101",
        "phone": "070-7954-3197",
        "x": "127.028057017322",
        "y": "37.4986170160755"
      }
    ]
  }
}
```

실제 응답에는 추가 필드와 검색 결과 메타데이터가 포함됩니다.

### 7.2 현재 API 설정

| 항목 | 값 |
|---|---|
| 검색 방식 | Kakao Local Keyword Search |
| 약국 카테고리 | `PM9` |
| 검색 결과 | 최대 15개 |
| 연결 타임아웃 | 3초 |
| 응답 읽기 타임아웃 | 5초 |
| DB 저장 | 사용하지 않음 |

---

## 8. 자주 발생하는 오류 및 해결 방법

### 8.1 카카오맵 스크립트를 불러오지 못했습니다.

**확인 사항**
1. `.env.local`에 JavaScript 키가 정상 등록되었는지 확인
2. REST API 키를 잘못 입력하지 않았는지 확인
3. 카카오맵 사용 설정이 활성화되어 있는지 확인
4. JavaScript SDK 허용 도메인 등록 여부 확인
5. Vite 개발 서버 재시작

Chrome 개발자 도구의 `Network` 탭에서 `sdk.js` 요청 상태를 확인합니다.

### 8.2 약국 검색 API 호출 실패 (D002)

**확인 사항**
- IntelliJ에 `KAKAO_REST_API_KEY` 등록 여부
- REST API 키의 유효성 및 API 사용 권한
- 네트워크 연결 상태
- 카카오 API 서버 응답 또는 타임아웃 발생 여부

### 8.3 CORS 오류

React와 Spring Boot 서버의 포트가 다르기 때문에 브라우저에서 CORS 오류가 발생할 수 있습니다.

`DisposalController.java`에서 프론트엔드 주소를 허용하도록 설정했는지 확인합니다.

허용 주소:

```text
http://localhost:5173
http://127.0.0.1:5173
```

### 8.4 약국 목록이 표시되지 않을 때

1. Spring Boot 서버 실행 여부 확인
2. API 응답의 `success` 값 확인
3. 검색 결과의 `documents` 배열 확인
4. 검색어를 `강남역 약국` 등으로 변경해 테스트
5. 브라우저 개발자 도구의 Console 및 Network 확인

---

## 9. Git 및 보안 관리

다음 파일은 Git에 업로드하지 않습니다.

```text
frontend/.env.local
backend/src/main/resources/application.yml
```

각 팀원은 로컬 환경에 자신의 설정 파일과 환경변수를 등록합니다.

Git에는 실제 키값 대신 환경변수명과 설정 방법만 공유합니다.

```text
KAKAO_REST_API_KEY
VITE_KAKAO_JAVASCRIPT_KEY
VITE_API_BASE_URL
```

**팀 공통 주의사항**
- GitHub Wiki에 REST API 키 원본을 작성하지 않습니다.
- API 키가 노출되었다면 카카오 개발자 콘솔에서 키 재발급 또는 교체를 검토합니다.
- JavaScript 키는 등록한 허용 도메인에서만 사용할 수 있도록 설정합니다.
- API 사용량 및 과금 정책을 확인합니다.
- 약국 검색 결과는 폐의약품 수거 가능 여부를 보장하지 않습니다.

---

## 10. 참고 링크

- [Kakao Developers](https://developers.kakao.com/)
- [카카오 개발자 콘솔](https://developers.kakao.com/console/app)
- [카카오맵 API 공식 문서](https://developers.kakao.com/docs/ko/kakaomap/common)
- [카카오 Local REST API 문서](https://developers.kakao.com/docs/ko/local/dev-guide)
- [카카오맵 JavaScript SDK 가이드](https://apis.map.kakao.com/web/guide/)

---

**작성 담당:** 최동우  
**관련 Issue:** #6  
**관련 PR:** #17  
**최종 업데이트:** 2026-10-22
