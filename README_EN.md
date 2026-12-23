[한국어](README.md) | English

<div align="center">
  <h1>🎭 OMIJOY</h1>
  <strong>A platform to discover, save, and share performing arts events and venues in one place</strong>
</div>

<br />

## 📋 Project Overview

- **Project Name**: OMIJOY
- **Team Name**: OMIJA
- **Development Period**: October 29 – December 10, 2025
- **Project Type**: Full-stack Web Application (React + Spring Boot)

## 🎯 Project Background

Although the performing arts and cultural industries have recovered since the COVID-19 pandemic, users unfamiliar with performing arts still face barriers to accessing relevant information. Searching for information scattered across regions and genres and navigating multiple ticketing websites can be inconvenient and inefficient.

OMIJOY combines **KOPIS public data, Kakao Maps, social login, and favorite/flag features** to provide an integrated platform where users can:

- Discover performances by region and genre in one place.
- View venue locations, amenities, and ongoing performances on a map.
- Save their favorite performances and venues.
- Share lists of favorite performances through a link.

---

## ✨ Key Features

OMIJOY integrates performance discovery, location-based venue information, favorites and flags, and an administrative dashboard.

### 🎫 Performance Discovery and Details

**Home Page**
- Top 10 box office rankings, discounted performances, children's performances, award-winning shows, and upcoming performances.
- Click a performance to view key information in a modal.

**Performance Listing Page**
- Search, filter, and sort performances by genre, date range, and other criteria.
- Browse performances in a card-based layout.

**Performance Details Page**
- Performance dates, venue, poster, and detailed description.
- Links to ticketing websites and production company information.

### 🗺️ Venue Maps and Location-Based Services

- Interactive venue map powered by Kakao Maps.
- Find venues near the user's current location or selected administrative region.
- Click a venue marker to view:
  - Venue details, including address and amenities.
  - A list of ongoing performances at the venue in a modal.

### 💖 Personalization and Sharing

**My Page**
- Saved favorite performances.
- Venue flags for bookmarking frequently visited venues.

**Performance Sharing**
- Share a list of favorite performances with other users through a link.

### 👤 Authentication and Administration

**Authentication**
- Email and password login.
- Google, Naver, and Kakao social login (OAuth2).
- Caps Lock detection and snackbar notifications for failed login attempts.
- Email and password format validation and password confirmation during registration.

**Admin Dashboard**
- Line chart showing daily new user registrations by month.
- Bar chart showing visits over the past seven days.
- Table of the top 10 most favorited performances.
- Sidebar navigation for administrator-only features.

### 🚀 CI/CD and Deployment Automation

- Separate frontend and backend CI/CD pipelines using **GitHub Actions**.
- When code is pushed to the `release` branch, the pipeline automatically:
  - Builds the applications (Frontend: Vite, Backend: Gradle).
  - Builds Docker images and pushes them to **Docker Hub**.
- A **GCP Compute Engine** VM pulls the latest images and uses `docker-compose` to stop existing containers and launch new ones.
- Developers can trigger automated builds, deployment, and restarts simply by pushing code.

---

## <span id="2">Feature Demonstrations 🚀</span>

<h3>1. Home</h3>
<table>
  <tbody>
    <tr>
      <td>Main Banner</td>
      <td>Main Listings</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/d3fed635-66ba-438a-aaee-2c7060211372" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/79c3918b-6302-4eb6-b98a-f353e45875d2" height="500px"/></td>
    </tr>
    <tr>
      <td>Horizontal Scrolling</td>
      <td>Performance Modal</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7e2602eb-6365-44d8-823d-074bbf0519e8" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/7bb4ca93-470c-47d0-a218-050c3b057072" height="500px"/></td>
    </tr>
  </tbody>
</table>

<h3>2. Performance Pages</h3>
<table>
  <tbody>
    <tr>
      <td>Performance List</td>
      <td>Infinite Scrolling</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7b226721-ad20-42c1-b61b-223e1de46853" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/be132013-ff37-4c71-abd1-b42ee98b0a2c" height="500px"/></td>
    </tr>
    <tr>
      <td>Performance Details</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/f3629fec-aef3-4bcf-aaee-b8062dbb3e24" height="500px"/></td>
    </tr>
  </tbody>
</table>

<h3>3. Map</h3>
<table>
  <tbody>
    <tr>
      <td>Interactive Map</td>
      <td>Venue Modal</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/5e115e56-c54c-4c37-9b4d-82f46998f770" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/6d92b648-2944-42bc-816f-03625d9f9719" height="500px"/></td>
    </tr>
  </tbody>
</table>

<h3>4. Login and Registration</h3>
<table>
  <tbody>
    <tr>
      <td>Login Page</td>
      <td>Registration Page</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/fa84f11f-78ea-41a0-8fe5-1595c5a70a5c" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/17bdfd73-e1ae-4764-9add-8f46e3f1ac2f" height="500px"/></td>
    </tr>
  </tbody>
</table>

<h3>5. My Page</h3>
<table>
  <tbody>
    <tr>
      <td>Profile</td>
      <td>Profile Image Editing</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/d6ea079f-2fdf-436f-a703-2536385388a0" height="500px"/></td>
      <td><img src="https://github.com/user-attachments/assets/6cf1f5e5-8b50-4be0-899f-c8d9ec042114" height="500px"/></td>
    </tr>
    <tr>
      <td>Saved Items</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/71dcd7fa-2d20-4f3e-a4bf-b642396cc1d4" height="500px"/></td>
    </tr>
  </tbody>
</table>

---

## 🛠️ Technology Stack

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

### External APIs

<p>
  <img src="https://img.shields.io/badge/KOPIS_API-0B5FFF?style=for-the-badge&logo=data&logoColor=white" />
  <img src="https://img.shields.io/badge/Kakao_Maps_API-FFCD00?style=for-the-badge&logo=kakaotalk&logoColor=black" />
  <img src="https://img.shields.io/badge/Google_OAuth-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <br/>
  + Other social login and external integration APIs
</p>

### DevOps / Infrastructure / Deployment

<p>
  <img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Hub-Registry-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GCP_Compute_Engine-VM-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white" />
  <img src="https://img.shields.io/badge/docker_compose-Orchestration-384D54?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-Proxy%20%26%20Static%20Serve-009639?style=for-the-badge&logo=nginx&logoColor=white" />
</p>

---

## 📂 Project Directory Structure

### Frontend

```bash
omijoy-frontend
├── .github/
├── .vscode/
├── node_modules/
├── src/
│   ├── apis/          # Axios instances and API wrappers
│   ├── components/    # Shared UI components
│   ├── configs/       # Configuration and constants
│   ├── hooks/         # Custom hooks
│   ├── pages/
│   │   ├── AdminDashboard/   # Admin dashboard
│   │   ├── Auth/             # Login / SignUp / OAuth2Redirect
│   │   ├── Home/             # Home page
│   │   ├── MyPage/           # Favorites and flags
│   │   ├── Performance/      # Performance listings and details
│   │   └── PerformancePlace/ # Venue map page
│   ├── routes/       # Routing configuration
│   ├── stores/       # Zustand global state
│   ├── types/        # TypeScript type definitions
│   └── utils/        # Shared utility functions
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
        │               ├── controller/   # REST API controllers
        │               ├── dto/          # Request/response DTOs
        │               ├── entity/       # Database entities
        │               ├── record/       # KOPIS XML mapping records
        │               │   └── kopis/
        │               ├── repository/   # JpaRepository interfaces
        │               ├── security/     # Spring Security and JWT
        │               │   └── filter/
        │               └── service/      # Business logic and API integration
        │                   └── kopis/
        └── resources/
            ├── static/
            └── templates/
```

---

## 🔗 Original Repositories

- [Frontend Repository](https://github.com/Team-OMIJA/omijoy_frontend)
- [Backend Repository](https://github.com/Team-OMIJA/omijoy_backend)
- [Team Organization](https://github.com/Team-OMIJA)
