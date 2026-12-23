<div align="center">
  <h1>🎭 OMIJOY</h1>
  <strong>공연과 공연장을 한 번에 탐색하고, 저장하고, 공유하는 공연 플랫폼</strong>
</div>

<br />

## 📋 프로젝트 개요
- **프로젝트명**: 오미조이 (OMIJOY)
- **팀명**: OMIJA
- **개발 기간**: 2025년 10월 29일 ~ 2025년 12월 10일
- **프로젝트 타입**: Full-stack Web Application (React + Spring Boot)

## 🎯 개발 배경

코로나 이후 공연·문화 산업은 다시 활성화되었지만, 여전히 **공연 문화에 익숙하지 않은 사용자들은 정보 접근성이 낮고** 적절한 공연 정보를 얻기 어렵습니다. 지역별·장르별로 흩어진 정보를 찾고, 예매 사이트를 일일이 옮겨 다니며 확인하는 과정은 번거롭고 비효율적입니다.  

OMIJOY는 **KOPIS 공공 데이터와 Kakao 지도, 소셜 로그인, 즐겨찾기/플래그 기능**을 결합하여,

- 공연 정보(지역별/장르별)를 한 곳에서 모아보고,
- 공연장 위치와 편의시설, 진행 중인 공연을 지도에서 확인하며,
- 마음에 드는 공연·공연장을 저장하고,  
- 좋아요(즐겨찾기)한 공연 목록을 **링크로 공유**할 수 있는

**공연·공연장 통합 플랫폼**을 목표로 제작되었습니다.

---
✨ 주요 기능
공연 탐색부터 위치 기반 공연장 정보, 즐겨찾기/플래그 관리, 관리자 대시보드까지 통합 제공됩니다.

🎫 공연 탐색 및 상세 보기
**홈 화면**
- 박스오피스 Top10, 할인/키즈/수상작/예정 공연 섹션
- 각 공연을 클릭 시 상세 모달로 주요 정보 제공

**공연 목록 페이지**
- 장르, 기간 등 다양한 조건으로 검색 / 필터 / 정렬
- 카드형 리스트로 공연 탐색

**공연 상세 페이지**
- 기간, 장소, 포스터, 상세 설명
- 예매 사이트 및 제작사 정보로 이동 가능

🗺️ 공연장 지도 및 위치 기반 서비스
- Kakao 지도 기반 공연장 지도 페이지
- 현재 위치 또는 선택한 지역(시·군·구) 주변 공연장 조회
- 공연장 마커 클릭 시
  - 공연장 상세 정보 (주소, 편의시설 등)
  - 해당 공연장에서 진행 중인 공연 목록 모달로 제공

💖 개인화 & 공유
**마이페이지**
- 내가 저장한 공연 즐겨찾기(Favorite) 리스트
- 공연장 플래그(Flag) 리스트 – 자주 가는 공연장 북마크

**공연 공유 기능**
- 좋아요한 공연 목록을 링크 형태로 다른 사용자에게 공유 가능

👤 인증 & 관리자 기능
**인증**
- 이메일/비밀번호 로그인
- Google / Naver / Kakao 소셜 로그인(OAuth2)
- CapsLock 감지, 로그인 실패 시 스낵바 알림
- 회원가입 시 이메일/비밀번호 형식 검증, 비밀번호 일치 확인

**관리자 대시보드**
- 월별 일간 신규 가입자 라인 차트
- 최근 7일 방문 수 바 차트
- 즐겨찾기 Top10 공연 테이블
- 사이드바 기반 관리자 전용 메뉴

🚀 CI/CD & 배포 자동화
- **GitHub Actions**를 이용해 프론트/백엔드 각각 CI/CD 파이프라인 구성
- `release` 브랜치에 코드가 푸시되면 자동으로:
  - 애플리케이션 빌드 (Frontend: Vite, Backend: Gradle)
  - Docker 이미지 빌드 후 **Docker Hub**에 푸시
- **GCP Compute Engine** VM에서 최신 이미지를 pull 한 뒤
  - `docker-compose`를 통해 기존 컨테이너 중단 및 새 컨테이너 재실행
- 개발자는 코드 푸시만으로 **자동 빌드 · 배포 · 재기동**까지 한 번에 처리 가능
  
## <span id="2">주요 기능🚀</span>
<h3>1. 홈</h3>
<table>
  <tbody>
    <tr>
      <td>메인 배너</td>
      <td>메인 목록</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/d3fed635-66ba-438a-aaee-2c7060211372" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/79c3918b-6302-4eb6-b98a-f353e45875d2" height="500px"/></td>
    </tr>
    <tr>
      <td>사이드 스크롤</td>
      <td>공연 모달</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7e2602eb-6365-44d8-823d-074bbf0519e8" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/7bb4ca93-470c-47d0-a218-050c3b057072" height="500px"/></td>
    </tr>
  </tbody>
</table>
<h3>2. 공연페이지</h3>
<table>
  <tbody>
    <tr>
      <td>공연 리스트</td>
      <td>무한 스크롤</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7b226721-ad20-42c1-b61b-223e1de46853" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/be132013-ff37-4c71-abd1-b42ee98b0a2c" height="500px"/></td>
    </tr>
    <tr>
      <td>공연 상세</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/f3629fec-aef3-4bcf-aaee-b8062dbb3e24" height="500px"/></td>
    </tr>
  </tbody>
</table>
<h3>3. 지도</h3>
<table>
  <tbody>
    <tr>
      <td>지도 동작 화면</td>
      <td>공연장 모달</td>
    </tr>
    <tr>
    <td><img src="https://github.com/user-attachments/assets/5e115e56-c54c-4c37-9b4d-82f46998f770" height="500px"/></td>
    <td><img src="https://github.com/user-attachments/assets/6d92b648-2944-42bc-816f-03625d9f9719" height="500px"/></td>
    </tr>
  </tbody>
</table>
<h3>4. 로그인, 회원가입</h3>
<table>
  <tbody>
    <tr>
      <td>로그인 화면</td>
      <td>회원가입 화면</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/fa84f11f-78ea-41a0-8fe5-1595c5a70a5c" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/17bdfd73-e1ae-4764-9add-8f46e3f1ac2f" height="500px"/></td>
    </tr>
  </tbody>
</table>
<h3>5. 마이 페이지 </h3>
<table>
  <tbody>
    <tr>
      <td>프로필</td>
      <td>이미지 수정</td>
    </tr>
    <tr>
    <td><img src="https://github.com/user-attachments/assets/d6ea079f-2fdf-436f-a703-2536385388a0" height="500px"/></td>
    <td><img src="https://github.com/user-attachments/assets/6cf1f5e5-8b50-4be0-899f-c8d9ec042114" height="500px"/></td>
    </tr>
    <tr>
      <td>스크랩</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/71dcd7fa-2d20-4f3e-a4bf-b642396cc1d4" height="500px"/></td>
    </tr>
  </tbody>
</table>

---

## 🛠️ 기술 스택

### Frontend
<p>
  <img src="https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-5.0.2-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-4.4.5-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Axios-1.13.1-5A29E4?style=for-the-badge&logo=axios&logoColor=white" />
  <img src="https://img.shields.io/badge/Zustand-5.0.8-764ABC?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/TanStack_Query-5.90.7-FF4154?style=for-the-badge&logo=react-query&logoColor=white" />
  <img src="https://img.shields.io/badge/React_Router_Dom-7.9.5-CA4245?style=for-the-badge&logo=react-router&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/MUI-7.3.5-007FFF?style=for-the-badge&logo=mui&logoColor=white" />
  <img src="https://img.shields.io/badge/Emotion-11.x-DB7093?style=for-the-badge&logo=emotion&logoColor=white" />
  <img src="https://img.shields.io/badge/Mantine_Carousel-8.3.8-339AF0?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Recharts-3.4.1-FF6384?style=for-the-badge&logo=chart.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Embla_Carousel-8.6.0-888888?style=for-the-badge&logo=react&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/Kakao_Maps_SDK-1.2.0-FFCD00?style=for-the-badge&logo=kakaotalk&logoColor=black" />
  <img src="https://img.shields.io/badge/Firebase-12.5.0-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
</p>

### Backend
<p>
  <img src="https://img.shields.io/badge/Spring_Boot-3.5.7-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Framework-6.2.12-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-17+-007396?style=for-the-badge&logo=java&logoColor=white" />
  <img src="https://img.shields.io/badge/JPA%20/%20Hibernate-6DB33F?style=for-the-badge&logo=hibernate&logoColor=white" />
</p>

### Database
<p>
  <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" />
</p>

### Security
<p>
  <img src="https://img.shields.io/badge/Spring_Security-6.5.6-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white" />
  <img src="https://img.shields.io/badge/OAuth2-FF7F00?style=for-the-badge&logo=openid&logoColor=white" />
</p>

### 외부 API
<p>
  <img src="https://img.shields.io/badge/KOPIS_API-0B5FFF?style=for-the-badge&logo=data&logoColor=white" />
  <img src="https://img.shields.io/badge/Kakao_Maps_API-FFCD00?style=for-the-badge&logo=kakaotalk&logoColor=black" />
  <img src="https://img.shields.io/badge/Google_OAuth-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <br/>
  + 기타 소셜 로그인 및 외부 연동 API
</p>

### DevOps / Infra / 배포

<p>
  <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Hub-Registry-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GCP_Compute_Engine-VM-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" />
  <img src="https://img.shields.io/badge/docker_compose-Orchestration-384D54?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-Proxy%20%26%20Static%20Serve-009639?style=for-the-badge&logo=nginx&logoColor=white" />
</p>

## 📂 프로젝트 폴더 구조

### Frontend

```bash
omijoy-frontend
├── .github/
├── .vscode/
├── node_modules/
├── src/
│   ├── apis/          # Axios 인스턴스 및 API 래퍼 (performance, performanceplace, favorite 등)
│   ├── components/    # 공용 UI 컴포넌트
│   ├── configs/       # 환경 설정, 상수 등
│   ├── hooks/         # 커스텀 훅 (예: useDeferredFavorite 등)
│   ├── pages/
│   │   ├── AdminDashboard/   # 관리자 대시보드
│   │   ├── Auth/             # Login / SignUp / OAuth2Redirect
│   │   ├── Home/             # 홈 화면
│   │   ├── MyPage/           # 마이페이지 (즐겨찾기/플래그)
│   │   ├── Performance/      # 공연 목록/상세
│   │   └── PerformancePlace/ # 공연장 지도 페이지
│   ├── routes/       # MainRouter, PerformanceRouter 등 라우팅 설정
│   ├── stores/       # Zustand 전역 상태 (principal, favorite 등)
│   ├── types/        # TypeScript 타입 정의
│   └── utils/        # 공통 유틸 함수
└── public/
```
### Backend
```bash
omijoy-backend/
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── example/
        │           └── omijoy_backend/
        │               ├── controller/   # FlagController, KopisController 등 REST API 컨트롤러
        │               ├── dto/          # 요청/응답 DTO
        │               ├── entity/       # User, PrfList, PrfDetail 등 엔티티
        │               ├── record/       # Kopis...Response, Kopis...Detail 등 KOPIS XML 매핑 레코드
        │               │   └── kopis/
        │               ├── repository/   # JpaRepository 인터페이스 모음
        │               ├── security/     # Spring Security, JWT 필터 및 설정
        │               │   └── filter/
        │               └── service/      # 비즈니스 로직 (PerformanceSyncService, Kopis 연동 서비스 등)
        │                   └── kopis/
        └── resources/
            ├── static/
            └── templates/
```

## 🔗 Original Repositories

- [Frontend Repository](https://github.com/Team-OMIJA/omijoy_frontend)
- [Backend Repository](https://github.com/Team-OMIJA/omijoy_backend)
- [Team Organization](https://github.com/Team-OMIJA)
