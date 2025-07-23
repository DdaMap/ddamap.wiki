# DdaMap 기술 스택

## Frontend
### React Native
- **프레임워크**: React Native
- **개발 언어**: JavaScript/TypeScript
- **주요 라이브러리**:
  - React Navigation (화면 전환)
  - React Native Maps (지도 표시)
  - **OkHttp**: HTTP 통신 라이브러리
  - Redux 또는 Context API (상태 관리)

### 개발 도구
- Expo 또는 React Native CLI
- Android Studio (Android 에뮬레이터)
- Xcode (iOS 시뮬레이터)

## Backend
### Spring Boot
- **프레임워크**: Spring Boot 3.x
- **개발 언어**: Java 17+
- **빌드 도구**: Gradle
- **주요 의존성**:
  - Spring Web (REST API)
  - Spring Data JPA
  - Spring Security (인증/인가)
  - **OkHttp**: 외부 API 통신 (따릉이 API, 지도 API)

### 데이터베이스
- **RDBMS**: PostgreSQL
- **확장**: PostGIS (지리 공간 데이터 처리)
- **ORM**: Hibernate/JPA

### API 문서화
- Swagger/OpenAPI 3.0
- Spring REST Docs

## 공통 기술
### 통신
- **프로토콜**: REST API
- **데이터 포맷**: JSON
- **HTTP 클라이언트**: OkHttp

### 버전 관리
- Git & GitHub
- Git Flow 브랜칭 전략

### 배포 (예정)
- Docker
- AWS EC2 / RDS
- GitHub Actions (CI/CD)

## 외부 API
- 서울시 따릉이 Open API
- 지도 API (선택 예정):
  - Kakao Maps API
  - Naver Maps API
  - Google Maps API

## 개발 환경
- **IDE**: 
  - IntelliJ IDEA (Backend)
  - Visual Studio Code (Frontend)
- **API 테스트**: Postman
- **DB 관리**: DBeaver 또는 pgAdmin