# 득템시루

**2026 모바일프로그래밍 1팀**

시흥시 매장의 마감 할인 식품을 예약하고 픽업하는 Android 서비스입니다. 지역화폐 시루와 카드·현금 결제는 앱에서 모의로 처리합니다.

[프로젝트](#프로젝트) · [팀 구성](#팀-구성) · [전체 저장소](https://github.com/orgs/deuktem-siru/repositories)

## 프로젝트

| 저장소 | 소개 | 바로가기 |
| --- | --- | --- |
| [Android](https://github.com/deuktem-siru/android-app) | 구매자 앱에서 상품을 주문하고 판매자 앱에서 주문과 픽업을 관리합니다. | [시작하기](https://github.com/deuktem-siru/android-app#시작하기) · [사용 방법](https://github.com/deuktem-siru/android-app#사용-방법) |
| [Backend](https://github.com/deuktem-siru/backend) | 매장, 상품, 주문, 픽업 정보를 두 앱에 제공하는 REST API입니다. | [시작하기](https://github.com/deuktem-siru/backend#시작하기) · [API 안내](https://github.com/deuktem-siru/backend#사용-방법) |
| [프로젝트 문서](../README.md) | 요구사항과 설계, 검증 범위와 배포 절차를 정리했습니다. | [요구사항](../docs/features/01-requirements.md) · [설계](../docs/architecture/01-architecture.md) |

<details>
<summary>핵심 기능과 주요 화면</summary>

<p align="center">
  <img src="../assets/key-features.svg" width="100%" alt="득템시루 핵심 기능"/>
</p>

2026-11-11 수정본을 Pixel 3a / Android 15 에뮬레이터와 로컬 데모 데이터로 촬영했습니다.

### 구매자 · 예약부터 픽업까지

| 01. 매장·할인 메뉴와 픽업 시간 | 02. 시루 결제 | 03. 픽업 코드·QR |
| :---: | :---: | :---: |
| <img src="../assets/captures/buyer-store.png" width="240" alt="구매자 매장·할인 메뉴와 픽업 시간"/> | <img src="../assets/captures/buyer-payment.png" width="240" alt="구매자 시루 결제"/> | <img src="../assets/captures/buyer-pickup.png" width="240" alt="구매자 픽업 코드·QR"/> |

### 판매자 · 상품 관리부터 주문·매출 확인까지

| 01. 상품관리 | 02. 주문 | 03. 매출 |
| :---: | :---: | :---: |
| <img src="../assets/captures/seller-products.png" width="240" alt="판매자 상품관리"/> | <img src="../assets/captures/seller-orders.png" width="240" alt="판매자 주문"/> | <img src="../assets/captures/seller-sales.png" width="240" alt="판매자 매출"/> |

</details>

<details>
<summary>기술 스택과 시스템 아키텍처</summary>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

<p align="center">
  <img src="../assets/architecture.svg" width="100%" alt="득템시루 시스템 아키텍처"/>
</p>

두 앱은 단일 백엔드·PostgreSQL 트랜잭션(Prometheus·Grafana 모니터링)을 사용하며 [android-app](https://github.com/deuktem-siru/android-app)의 `buyer`·`seller`·`common` 모듈로 구성합니다. 백엔드(헥사고날)와 Android(MVVM·클린)의 경계는 [아키텍처 설계](../docs/architecture/01-architecture.md#아키텍처와-경계)를 따릅니다.

</details>

<details>
<summary>2026학년도 1학기 지역사회참여교과 우수사례 포스터</summary>

<p align="center">
  <img src="https://img.shields.io/badge/2026학년도%201학기%20지역사회참여교과%20우수사례-FFB300?style=for-the-badge&logoColor=white" alt="2026학년도 1학기 지역사회참여교과 우수사례"/>
</p>

<p align="center">
  <img src="../assets/poster.webp" width="480" alt="득템시루 프로젝트 포스터"/>
</p>

</details>

## 팀 구성

| 팀원 | 역할 | 담당 업무 |
| :---: | --- | --- |
| <a href="https://github.com/Asterisk0707"><img src="https://github.com/Asterisk0707.png?size=160" width="64" height="64" alt="한동혁"/></a><br/>[한동혁](https://github.com/Asterisk0707) | 팀장 · 프론트엔드 | 구매자 앱 (지도 SDK, 장바구니·찜, 경로 안내) |
| <a href="https://github.com/ken-jeong"><img src="https://github.com/ken-jeong.png?size=160" width="64" height="64" alt="정상겸"/></a><br/>[정상겸](https://github.com/ken-jeong) | 기획 · 풀스택 | 구매자·판매자 앱 및 백엔드 연동, 테스트·모니터링, 문서 작성 |
| <a href="https://github.com/Movinggun-bit"><img src="https://github.com/Movinggun-bit.png?size=160" width="64" height="64" alt="이동건"/></a><br/>[이동건](https://github.com/Movinggun-bit) | 풀스택 · 인프라 | 백엔드 ERD·API 설계, Kakao 로그인, AWS 배포 |
| <a href="https://github.com/yeonwuyoo"><img src="https://github.com/yeonwuyoo.png?size=160" width="64" height="64" alt="유연우"/></a><br/>[유연우](https://github.com/yeonwuyoo) | 프론트엔드 · PPT | 판매자 앱 (픽업 코드, 상품관리·고객 알림), 발표 자료 |
| <a href="https://github.com/Ra-seungmin"><img src="https://github.com/Ra-seungmin.png?size=160" width="64" height="64" alt="라승민"/></a><br/>[라승민](https://github.com/Ra-seungmin) | 프론트엔드 | 구매자 앱 (UI) |
