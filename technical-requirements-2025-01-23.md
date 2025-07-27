---
published: 2025-07-27T21:08:49+09:00
lastModified: 2025-07-27T21:08:49+09:00
---

# DdaMap 기술 요구사항 정리 - 2025-01-23

## Frontend 요구사항 (지한얼)
- **현재 상태**: React Native 첫 프로젝트
- **필요 작업**: 
  - React Native 문법 학습
  - 기본 컴포넌트 구조 익히기
  - 지도 API 연동 실험

## Backend 핵심 기능 - 경로 생성 API

### 경로 구성 (3구간)
1. **구간 1**: 출발지 → 따릉이 대여소
2. **구간 2**: 따릉이 대여소 → 따릉이 반납소 (자전거 이용 구간)
3. **구간 3**: 따릉이 반납소 → 도착지

### API 엔드포인트 설계 옵션

#### 옵션 1: 사용자 지정 대여소/반납소
```
POST /api/routes/manual
{
  "origin": { "lat": 37.123, "lng": 126.123 },
  "destination": { "lat": 37.456, "lng": 126.456 },
  "rentalStation": "ST001",  // 사용자가 선택한 대여소 ID
  "returnStation": "ST015"    // 사용자가 선택한 반납소 ID
}
```

#### 옵션 2: 자동 최적 경로 계산
```
POST /api/routes/auto
{
  "origin": { "lat": 37.123, "lng": 126.123 },
  "destination": { "lat": 37.456, "lng": 126.456 }
}
```
- 시스템이 자동으로 최적의 대여소/반납소 선택
- 출발지에서 가장 가까운 대여소 찾기
- 도착지에서 가장 가까운 반납소 찾기

### 응답 데이터 구조
```json
{
  "totalDistance": 5420,  // 전체 거리 (미터)
  "totalDuration": 1200,  // 예상 시간 (초)
  "segments": [
    {
      "type": "walking",
      "from": "출발지",
      "to": "강남역 1번 대여소",
      "distance": 320,
      "polyline": "encoded_polyline_string",
      "duration": 300
    },
    {
      "type": "cycling",
      "from": "강남역 1번 대여소",
      "to": "잠실역 3번 반납소",
      "distance": 4800,
      "polyline": "encoded_polyline_string",
      "duration": 720,
      "availableBikes": 12  // 현재 대여 가능 자전거 수
    },
    {
      "type": "walking",
      "from": "잠실역 3번 반납소",
      "to": "도착지",
      "distance": 300,
      "polyline": "encoded_polyline_string",
      "duration": 180
    }
  ]
}
```

## 필요한 Backend 구현 사항

### 1. 데이터베이스 설계
- 따릉이 대여소 테이블 (위치, ID, 이름)
- PostGIS 확장 설치 (위치 기반 쿼리)

### 2. 외부 API 연동
- 지도 API (경로 계산)
- 따릉이 실시간 API (자전거 대수)

### 3. 핵심 로직
- 가장 가까운 대여소/반납소 찾기 알고리즘
- 3구간 경로 조합 로직
- 폴리라인 병합 처리

## 작업 분담

### 김태희 담당
1. **API 응답 표준화 설계**
   - 성공/실패 응답 포맷 정의
   - 에러 코드 체계 설계
   - API 문서 템플릿 작성

2. **더미 데이터 기반 경로 API 구현**
   - 하드코딩된 따릉이 대여소 목록 (10-20개)
   - 더미 경로 데이터로 3구간 응답 생성
   - 프론트엔드 개발을 위한 Mock API 제공

### 박의연 담당
1. **데이터베이스 인프라 구축**
   - PostgreSQL + PostGIS 설치 및 설정
   - 따릉이 대여소 테이블 스키마 설계
   - 위치 인덱싱 설정

2. **위치 기반 검색 로직**
   - 가장 가까운 대여소 찾기 쿼리
   - 범위 기반 대여소 검색
   - 실제 따릉이 API 연동 준비

## 협업 포인트
- 김태희의 API 응답 포맷을 박의연이 실제 구현 시 그대로 사용
- 더미 데이터 구조를 실제 DB 스키마 설계에 반영
- 독립적으로 작업하되, API 인터페이스는 일치시키기