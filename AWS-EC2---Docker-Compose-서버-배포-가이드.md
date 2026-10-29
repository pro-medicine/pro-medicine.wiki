# 🚀 약쏙 — AWS EC2 + Docker Compose 서버 배포 가이드
 
## 1. 개요
 
약쏙 프로젝트를 **AWS EC2 한 대**에 **Docker Compose**로 배포한 과정과 방법을 정리합니다.
 
- 배포 주소: **http://43.202.45.144**
- 배포 브랜치: `feat/docker`
### 1.1 배포 구조
 
```
[사용자 브라우저]
      │  http://43.202.45.144 (80번 포트)
      ▼
┌──────────────────────── EC2 (Ubuntu, t3.micro) ────────────────────────┐
│                                                                         │
│  frontend 컨테이너 (nginx)                                              │
│   ├─ /        → React 빌드 결과(dist) 제공                              │
│   └─ /api/**  → backend 컨테이너로 전달                                 │
│                     │                                                   │
│                     ▼                                                   │
│  backend 컨테이너 (Spring Boot, 8080 · 외부 비공개)                     │
│                     │                                                   │
│                     ▼                                                   │
│  mysql 컨테이너 (MySQL 8.0, 3306 · 외부 비공개)                         │
│   └─ 최초 기동 시 backend/schema.sql 자동 실행                          │
└─────────────────────────────────────────────────────────────────────────┘
```
 
### 1.2 사용 기술
 
| 구분 | 기술 | 비고 |
|---|---|---|
| 서버 | AWS EC2 | 서울 리전, Ubuntu, t3.micro, 20GiB |
| 컨테이너 | Docker, Docker Compose v2 | `docker compose` (띄어쓰기) 명령 사용 |
| 웹 서버 | nginx (alpine) | 정적 파일 제공 + `/api` 리버스 프록시 |
| 백엔드 | Spring Boot (Java 21) | 빌드된 jar 실행 |
| DB | MySQL 8.0 컨테이너 | RDS 대신 사용 (비용 절감) |
 
### 1.3 빌드 방식
 
Dockerfile은 **이미 빌드된 결과물(jar, dist)을 복사해서 실행만** 합니다.
(교육장 네트워크에서 컨테이너 내부 다운로드가 차단되어 Docker 안에서 빌드하는 방식은 사용하지 않음)
 
> ⚠️ **`docker compose up` 전에 반드시 백엔드·프론트 빌드를 먼저 해야 합니다.**
 
---
 
## 2. AWS 준비 (최초 1회)
 
### 2.1 계정
- AWS **무료 플랜(Free plan)** 사용 — 크레딧 소진 또는 가입 후 6개월이 지나면 계정이 자동으로 닫힘 (유료 업그레이드 전까지 카드 청구 없음)
- ⚠️ 콘솔의 **조직(Organizations)**, **IAM Identity Center**는 켜지 말 것 → 무료 플랜이 즉시 유료로 전환됨
- 팀원 계정이 필요하면 **IAM → 사용자**로 생성
- 콘솔 접속 시 **오른쪽 위 리전이 `아시아 태평양(서울)`인지** 항상 확인
### 2.2 EC2 인스턴스
 
| 항목 | 설정 |
|---|---|
| 이름 | `yakssok-server` |
| AMI | Ubuntu Server LTS |
| 인스턴스 유형 | t3.micro |
| 스토리지 | 20 GiB |
| 퍼블릭 IP | 43.202.45.144 |
 
### 2.3 보안 그룹 (인바운드 규칙)
 
| 포트 | 용도 | 소스 |
|---|---|---|
| 22 | SSH / EC2 인스턴스 연결 | 0.0.0.0/0 |
| 80 | HTTP (nginx) | 0.0.0.0/0 |
| 443 | HTTPS (추후) | 0.0.0.0/0 |
 
> 8080(Spring), 3306(MySQL)은 **열지 않습니다.** 모든 요청은 nginx(80)를 거칩니다.
 
### 2.4 서버 접속
AWS 콘솔 → **EC2 → 인스턴스** → `yakssok-server` 선택 → **연결** → **EC2 인스턴스 연결** → 사용자 이름 `ubuntu` → **연결**
 
> 💡 브라우저 터미널에서 **Ctrl + V는 두 번 붙여넣어지는 문제**가 있습니다. **마우스 우클릭**으로 붙여넣으세요.
 
### 2.5 서버 초기 설정
 
```bash
# Docker + Docker Compose 설치
curl -fsSL https://get.docker.com | sudo sh
 
# sudo 없이 docker 사용 (적용하려면 재접속)
sudo usermod -aG docker ubuntu
 
# 스왑 메모리 2GB (t3.micro 메모리 1GB 보완)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
 
# 서버에서 빌드하기 위한 Java 21, Node 설치
sudo apt update && sudo apt install -y openjdk-21-jdk-headless nodejs npm
```
 
확인:
```bash
docker --version && docker compose version && free -h
java -version && node -v
```
 
---
 
## 3. 배포 관련 파일
 
```
pro-medicine/
├── docker-compose.yml          # 컨테이너 3개 구성
├── .env                        # ❌ Git 미포함 — Docker용 DB 계정
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── .env                    # ❌ Git 미포함 — 카카오 REST 키 등
│   └── src/main/resources/
│       └── application.yml     # ❌ Git 미포함 — 서버에 직접 생성 필요
└── frontend/
    ├── Dockerfile
    ├── .dockerignore
    ├── nginx.conf
    ├── .env.production         # 배포 빌드용 (Git 포함)
    └── .env.local              # ❌ Git 미포함 — 카카오 JS 키
```
 
### 3.1 `docker-compose.yml`
 
```yaml
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: yakssok
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      TZ: Asia/Seoul
      LANG: C.UTF-8
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --skip-character-set-client-handshake
    volumes:
      - mysql-data:/var/lib/mysql
      - ./backend/schema.sql:/docker-entrypoint-initdb.d/schema.sql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 20
 
  backend:
    build: ./backend
    env_file: ./backend/.env
    environment:
      MYSQL_URL: jdbc:mysql://mysql:3306/yakssok?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&allowPublicKeyRetrieval=true&useSSL=false
      MYSQL_USERNAME: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      TZ: Asia/Seoul
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
    depends_on:
      mysql:
        condition: service_healthy
    restart: on-failure
 
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend
 
volumes:
  mysql-data:
```
 
| 설정 | 이유 |
|---|---|
| `LANG: C.UTF-8` | `schema.sql` 실행 시 한글 깨짐 방지 |
| `schema.sql` 마운트 | DB가 **처음 만들어질 때 한 번만** 테이블·예시 데이터 생성 |
| `mysql-data` 볼륨 | 컨테이너를 껐다 켜도 DB 데이터 유지 |
| `MYSQL_URL` 등 | `backend/.env`의 로컬 DB 설정을 컨테이너 DB로 덮어씀 |
| `TZ: Asia/Seoul` | 복용 기록 날짜가 한국 시간 기준으로 계산되도록 |
| `SPRING_JPA_HIBERNATE_DDL_AUTO: update` | ⚠️ **임시 조치** — `schema.sql`이 최신 엔티티와 달라서 추가 |
| `restart: on-failure` | 백엔드가 MySQL보다 먼저 접속에 실패해도 자동 재시작 |
 
### 3.2 `backend/Dockerfile`
 
```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```
 
### 3.3 `backend/.dockerignore`
 
```
.env
.gradle
.idea
http
```
> `.env`를 제외해서 **카카오 키 등이 이미지에 들어가지 않도록** 합니다.
 
### 3.4 `frontend/Dockerfile`
 
```dockerfile
FROM nginx:alpine
COPY dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```
 
### 3.5 `frontend/.dockerignore`
 
```
node_modules
```
 
### 3.6 `frontend/nginx.conf`
 
```nginx
server {
  listen 80;
 
  location / {
    root /usr/share/nginx/html;
    try_files $uri /index.html;
  }
 
  location /api/ {
    proxy_pass http://backend:8080;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```
 
| 설정 | 이유 |
|---|---|
| `try_files $uri /index.html` | React 라우터 경로에서 새로고침해도 404 안 나게 |
| `proxy_set_header Host $http_host` | **없으면 POST 요청이 403(CORS)으로 거절됨** (아래 트러블슈팅 참고) |
 
### 3.7 `frontend/.env.production`
 
```
VITE_API_BASE_URL=
```
- `npm run build` 시 `.env.local`보다 우선 적용
- 값을 비워서 API를 `/api/...` 상대경로로 호출 → nginx를 거쳐 백엔드로 전달
- `npm run dev`(로컬 개발)는 기존 `.env.local` 값을 그대로 사용
### 3.8 `DisposalMapPage.jsx` 수정 사항
 
```js
// 변경 전
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;
 
// 변경 후 (배포 대응)
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || window.location.origin;
```
- `VITE_API_BASE_URL`이 비어 있으면 **현재 접속 주소**를 기준으로 `/api/...` 호출
- 값이 비어 있을 때 에러를 던지던 `if (!API_BASE_URL) throw ...` 로직은 주석 처리
---
 
## 4. Git에 없는 파일 (직접 생성)
 
> 실제 값은 Wiki·Issue·PR에 적지 않고 **팀 보안 저장소**에서 공유합니다.
 
### 4.1 루트 `.env` — Docker용 DB 계정
 
```
DB_ROOT_PASSWORD=루트_비밀번호
DB_USER=yakssok
DB_PASSWORD=유저_비밀번호
```
- 컨테이너용 MySQL을 새로 만들 때 쓰는 값이라 **로컬 MySQL 비밀번호와 달라도 됨**
- `$`, `#` 특수문자는 사용하지 않기
- `.gitignore`에 루트 `.env` 추가 완료
### 4.2 `backend/.env`
 
```
KAKAO_REST_API_KEY=카카오_REST_API_키
(그 외 로컬 개발용 MYSQL_URL 등 — Docker에서는 docker-compose.yml 값으로 덮어씀)
```
> 팀 카카오맵 가이드는 IntelliJ 실행 설정에 키를 넣도록 되어 있지만, **Docker는 `backend/.env`에서만 읽습니다.**
 
### 4.3 `frontend/.env.local`
 
```
VITE_KAKAO_JAVASCRIPT_KEY=카카오_JavaScript_키
```
> 서버에서는 `VITE_API_BASE_URL` 줄은 넣지 않습니다.
 
### 4.4 `backend/src/main/resources/application.yml`
- Git에 올리지 않는 파일이라 서버에서 `git clone` 후 **반드시 직접 생성**
- 로컬 파일 내용을 그대로 복사 (값은 `${MYSQL_URL}` 같은 변수라 비밀값 없음)
- ⚠️ 없으면 `Failed to configure a DataSource: 'url' attribute is not specified` 에러
---
 
## 5. 로컬에서 Docker로 실행하기
 
> Docker Desktop 실행 필요 (켜두기만 하면 됨)
 
```powershell
# 1. 백엔드 빌드
cd backend
.\gradlew.bat clean bootJar -x test
cd ..
 
# 2. 프론트 빌드
cd frontend
npm run build
cd ..
 
# 3. 실행
docker compose up -d --build
```
 
- 1분 정도 기다린 뒤 `docker compose logs backend | Select-String "Started Application"` 확인
- 접속: **http://localhost**
- ⚠️ IntelliJ의 ▶ 실행 버튼은 누르지 않습니다 (Spring은 컨테이너 안에서 실행됨)
---
 
## 6. EC2 최초 배포
 
```bash
# 1. 코드 받기
git clone -b feat/docker https://github.com/pro-medicine/pro-medicine.git
cd pro-medicine
 
# 2. Git에 없는 파일 4개 생성 (4장 참고)
nano .env
nano backend/.env
nano frontend/.env.local
nano backend/src/main/resources/application.yml
 
# 3. 백엔드 빌드 (최초 15~20분, 이후 2~5분)
cd backend && chmod +x gradlew && ./gradlew clean bootJar -x test && cd ..
 
# 4. 프론트 빌드
cd frontend && npm ci && npm run build && cd ..
 
# 5. 실행
docker compose up -d --build
 
# 6. 백엔드 기동 확인 (1~2분 소요)
docker compose logs backend | grep "Started Application"
 
# 7. nginx 재시작 (502 방지)
docker compose restart frontend
```
 
접속: **http://43.202.45.144**
 
### nano 사용법
| 동작 | 키 |
|---|---|
| 붙여넣기 | 마우스 우클릭 (한 번만!) |
| 저장 | `Ctrl + O` → `엔터` |
| 나가기 | `Ctrl + X` |
| 한 줄 삭제 | `Ctrl + K` |
 
붙여넣은 뒤 `cat -n 파일이름`으로 **두 번 들어가지 않았는지** 꼭 확인하세요.
 
---
 
## 7. 코드 업데이트 후 재배포
 
```bash
cd ~/pro-medicine
git pull
 
cd backend && ./gradlew clean bootJar -x test && cd ..
cd frontend && npm ci && npm run build && cd ..
 
docker compose up -d --build
# 1~2분 뒤 Started Application 확인 후
docker compose restart frontend
```
 
---
 
## 8. 자주 쓰는 명령어
 
| 하고 싶은 것 | 명령어 |
|---|---|
| 켜기 | `docker compose up -d` |
| 코드 변경 후 켜기 | `docker compose up -d --build` |
| 상태 확인 | `docker compose ps` |
| 백엔드 로그 | `docker compose logs backend --tail 50` |
| 백엔드 기동 확인 | `docker compose logs backend \| grep "Started Application"` |
| nginx 재시작 | `docker compose restart frontend` |
| 끄기 (DB 유지) | `docker compose down` |
| 끄고 DB까지 삭제 | `docker compose down -v` ⚠️ 데이터 전부 삭제 |
 
> `-d` 없이 `docker compose up`을 실행하면 그 터미널에 입력하는 키가 단축키(`d` = Detach 등)로 처리되어 컨테이너가 꺼질 수 있습니다. **항상 `-d`를 붙여 실행하세요.**
 
---
 
## 9. 트러블슈팅
 
| 증상 | 원인 | 해결 |
|---|---|---|
| `gradlew bootJar` 중 `Remote host terminated the handshake` | 교육장 네트워크가 컨테이너 내부 다운로드 차단 | jar·dist를 컨테이너 밖에서 빌드하는 방식으로 변경 |
| `"/dist": not found` | `.dockerignore`에 `dist`가 있거나 `npm run build` 안 함 | `.dockerignore`에서 `dist` 제거, 빌드 먼저 |
| 화면 한글이 `ê¹€ë¯¼ì§€`처럼 깨짐 | MySQL이 `schema.sql`을 latin1로 읽음 | mysql에 `LANG: C.UTF-8` 추가 → `docker compose down -v` → 다시 `up` |
| MySQL `Too many arguments (first extra is '-')` | `command` 줄이 붙여넣기 중 깨짐 | 한 줄로 다시 작성 → `down -v` 후 재실행 |
| 복용 체크 등 **POST 요청만 403** | nginx가 Host를 `backend:8080`으로 바꿔서 CORS 위반 | nginx.conf에 `proxy_set_header Host $http_host` |
| 폐의약품 `localhost:8080` CORS 에러 | `.env.local`의 `VITE_API_BASE_URL`이 빌드에 포함 | `.env.production` 추가 + `DisposalMapPage.jsx` 수정 |
| `Failed to construct 'URL': Invalid base URL` | `new URL(path, "")` — 기준 주소가 빈 문자열 | `API_BASE_URL \|\| window.location.origin` 사용 후 **재빌드** |
| 친구 API 500 `Unknown column 'created_by'` | `schema.sql`이 최신 엔티티와 다름 (`follows` 컬럼 누락) | 임시: `SPRING_JPA_HIBERNATE_DDL_AUTO: update` / 근본: `schema.sql` 최신화 |
| 모든 API 502, 홈에 SAMPLE DATA | 백엔드가 아직 기동 중이거나 nginx가 예전 백엔드 주소 사용 | `Started Application` 확인 후 `docker compose restart frontend` |
| 카카오 `sdk.js` 401 | JS SDK 도메인에 접속 주소 미등록 | 카카오 콘솔 → 플랫폼 키 → JavaScript 키 → **JavaScript SDK 도메인**에 `http://localhost`, `http://43.202.45.144` 추가 |
| 로컬 Docker에서만 약국 검색 500 | 교육장 네트워크가 컨테이너 → 카카오 연결 차단 | EC2에서는 정상 동작 |
| `Failed to configure a DataSource: 'url'...` | 서버에 `application.yml` 없음 (Git 미포함) | 서버에 직접 생성 후 **백엔드 재빌드** |
| `application.yml` YAML 에러 `line 23, column 44` | 붙여넣기가 두 번 되면서 줄이 이어 붙음 | `cat -n`으로 확인 후 중복 제거 |
| 브라우저 콘솔 `contentscript.js` 경고 | 브라우저 확장 프로그램 메시지 | 무시 (시크릿 창에선 안 나옴) |
 
---
 
## 10. 남은 과제
 
- [ ] `schema.sql`의 `follows` 테이블에 `created_by`, `deleted_at` 컬럼 반영 → 반영 후 `SPRING_JPA_HIBERNATE_DDL_AUTO` 제거
- [ ] **탄력적 IP** 연결 (EC2를 중지했다 켜면 퍼블릭 IP가 바뀜)
- [ ] GitHub Actions로 자동 배포 (CI/CD)
- [ ] 무중단 배포
- [ ] 도메인 연결 및 HTTPS 적용
- [ ] `feat/docker` → `develop` 병합 후 서버 배포 브랜치 변경
---
 
## 11. 비용 관리
 
- 무료 플랜 크레딧으로 운영 (EC2 t3.micro 기준 월 약 $10 내외)
- **결제 알림**(프리 티어 알림, CloudWatch 결제 알림) 설정 완료
- 장기간 사용하지 않을 때는 인스턴스 **중지** (단, IP가 바뀜 → 탄력적 IP 권장)
- 다른 리전에 실수로 만든 리소스가 없는지 가끔 확인
---