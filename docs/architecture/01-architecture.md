# 기술 구조 및 설계 — 득템시루

[요구사항](../features/01-requirements.md)을 구현하는 아키텍처·소스 구조와 남은 작업을 다룬다(검증: [테스트 명세](../development/01-verification.md), 실행: [관련 저장소](../../README.md#관련-저장소)).

## 아키텍처와 경계

API·DB·앱 ID·저장소 키를 유지하며 백엔드(`com.deuktemsiru`)는 헥사고날, Android는 MVVM·클린 아키텍처로 패키지를 분리한다.

### 백엔드 경계

| 패키지 | 책임 |
| --- | --- |
| `domain` | 업무 모델·상태, JPA 매핑 |
| `application` | `service`·`dto`, `port/out`(`EntityStore`, `PageQuery`, `IntegrationPorts.kt`의 `IdentityProvider`·`TokenIssuer`·`ImageStorage`·`PushSender`) |
| `adapter/inbound/web` | HTTP 입력 검증·변환, 서비스 직접 호출 |
| `adapter/out/{persistence,...}` | Spring Data JPA·페이지 변환 및 인증·이미지·푸시 외부 연동 |
| `configuration`, `common` | 빈 조립·시드, 오류 처리 등 공통 지원 |

의존성은 `web → application → domain`, `adapter/out → application/port/out`이다. 포트에 Spring Data 타입을 노출하지 않으며 도메인 JPA와 서비스의 Spring DI·트랜잭션은 유지한다.

### Android 경계

| 패키지 | 책임 |
| --- | --- |
| `domain/{model,repository}` | 도메인 모델(Gson 무의존)·결제/가격/판매 규칙, suspend 저장소 계약 |
| `data` | Retrofit·OkHttp, `WireJson.kt`·별칭 어댑터, 저장소·업로드·세션 구현 |
| `presentation/{view,viewmodel,widget}` | 화면·어댑터·차트, `AppViewModel`·StateFlow 상태 조정(구매자 `Home`·`Store`·`Cart`·`PaymentViewModel`, 판매자 `SalesViewModel`) |
| 루트 `AppGraph` | 앱별 저장소 주입과 ViewModel factory 조립 |

의존성은 `View → ViewModel → domain`, `data → domain`이다. ViewModel은 View·Context·ViewBinding을 보관하지 않고 Kotlin 인터페이스 위임으로 저장소를 호출한다(일부 View 세션 접근과 루트 진입점은 유지).

## 소스 구조

- **백엔드**(`backend/`, Kotlin·JDK 21·Spring Boot 4·JPA·PostgreSQL 18.7): Flyway V1~V5, Actuator·Prometheus·Grafana를 사용하며 FCM은 `APP_FCM_ENABLED=true`로 활성화한다.
- **Android**(`android-app/`, minSdk 29): 구매자 `buyer`(XML·Navigation), 판매자 `seller`(XML·Activity, mock 유지), 공통 라이브러리 `common`(인증·카카오·암호화 저장소·푸시)으로 구성한다.
- **계약·변경**: [데이터 모델](02-data-model.md)과 [배포 가이드](../operations/01-deploy.md)를 따른다. API 변경 시 백엔드와 두 앱(`ApiService.kt`·`ApiModels.kt`·`common`), DB 변경 시 엔티티와 새 Flyway SQL을 함께 수정한다.

## REST API 계약

요청과 응답 규칙은 [REST API 계약](../api/README.md)에서 확인한다.

## 남은 작업과 리스크

| 단계 / 항목 | 계획·현재 제약 | 재개 조건·확인할 내용 |
| --- | --- | --- |
| P0 안전장치 | 결제 통합 검사·prod 설정 회귀 고정 | CI 상시 통과 유지 |
| P1 이미지 (로컬 `uploads/menu-images`) | `ImageStorage.save`(`MenuImageStorageService`)를 S3+CloudFront(OAC, IAM `s3:PutObject/GetObject/DeleteObject`)로 교체(dev는 로컬 유지) | `aws s3 sync` 이관, DB `/uploads/...` URL 치환, 인스턴스 교체 후 조회 검증 |
| P1 배포·릴리스 | [수동 배포](../operations/01-deploy.md#3-수동-배포) 및 두 앱 릴리스 구성 | HTTPS·서명·Kakao·FCM 설정 및 실기기 점검 |
| 운영 DB 초기화 | V1~V5에 초기 테이블 생성 SQL이 없음 | [배포 전 DB 준비](../operations/01-deploy.md#배포-전-db-준비)에 따라 초기 스키마 구성 |
| 정산·인증·시크릿·부하·P2 | 수기 송금, 단일 `APP_ADMIN_TOKEN`, 환경 파일 시크릿, k6 기준 미정, 폴링·신고·차트 개선 | 운영 정책·목표 부하 확정 후 P1 이후 반영 |
