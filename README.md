# 득템시루 문서

## 소개

득템시루는 근처 매장의 마감 임박 식품을 예약하고 매장에서 수령하는 서비스입니다.

[시작하기](#시작하기) · [사용 방법](#사용-방법) · [테스트](#테스트) · [관련 문서](#관련-문서)

### 핵심 기능

구매자는 할인 상품을 주문하고, 판매자는 주문 승인부터 픽업 확인까지 처리합니다.

![핵심 기능](assets/key-features.svg)

### 주요 화면

[구매자 주문](assets/captures/buyer-payment.png) · [픽업 코드](assets/captures/buyer-pickup.png) · [판매자 주문 관리](assets/captures/seller-orders.png)

## 기술 스택

Android 앱은 Kotlin과 Retrofit을 사용합니다. 서버는 Kotlin, Spring Boot, JPA와 PostgreSQL을 사용합니다.

### 아키텍처

두 Android 앱은 공통 모듈과 하나의 백엔드를 공유합니다. [설계 문서](docs/architecture/01-architecture.md) · [데이터 모델](docs/architecture/02-data-model.md) · [구조도](assets/architecture.svg)

## 시작하기

저장소 루트에서 `mise install`을 실행합니다. [작업 목록](mise.toml)은 `mise tasks`로 확인하고 기본 검사는 `mise run check`로 실행합니다.

### 사전 요구사항

이 저장소는 공용 문서와 조직 소개를 관리합니다. 실행하려면 [백엔드](https://github.com/deuktem-siru/backend)와 [Android](https://github.com/deuktem-siru/android-app) 저장소를 준비합니다.

### 설치 및 실행

1. [백엔드 실행 안내](https://github.com/deuktem-siru/backend#시작하기)에 따라 로컬 서버를 시작합니다.
2. [Android 설정과 빌드](https://github.com/deuktem-siru/android-app#시작하기)에 따라 서버 주소를 설정하고 두 앱을 실행합니다.

## 사용 방법

구매자 앱에서 상품을 선택해 주문하고 판매자 앱에서 승인합니다. 구매자 앱에서 픽업 코드를 확인한 뒤 판매자 앱에서 수령을 처리합니다. [업무 규칙](docs/features/01-requirements.md#현재-업무-규칙)

## 테스트

[백엔드 테스트](https://github.com/deuktem-siru/backend#테스트)와 [Android 테스트](https://github.com/deuktem-siru/android-app#테스트)를 각 저장소에서 실행합니다. 실기기와 배포 환경의 검증 범위는 [검증 기준](docs/development/01-verification.md)에서 확인합니다.

## 관련 문서

<!-- doc-standard:start — check_docs.py --sync로 동기화한다. 이 구간은 직접 고치지 않는다. -->
[프로젝트 문서 목차](docs/README.md)에서 설계, 개발과 검증, 기능, API, 설계 결정, 운영 자료를 찾을 수 있다.
<!-- doc-standard:end -->

[작업 지침](AGENTS.md) · [요구사항](docs/features/01-requirements.md) · [API 계약](docs/api/README.md) · [배포](docs/operations/01-deploy.md) · [화면과 팀 구성](profile/README.md)

### 관련 저장소

| 저장소 | 경로 | 내용 |
| --- | --- | --- |
| [Backend](https://github.com/deuktem-siru/backend) | `backend/` | 서버·DB·API 테스트·배포 |
| [Android](https://github.com/deuktem-siru/android-app) | `android-app/` | 구매자 `buyer`·판매자 `seller`·공통 `common` |
| [문서](https://github.com/deuktem-siru/.github) | `docs/` | 문서 및 GitHub 조직 소개 |
