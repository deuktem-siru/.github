# 테스트 명세 — 득템시루

완료 기준: [요구사항](../features/01-requirements.md) · 구조·남은 작업: [기술 구조](../architecture/01-architecture.md) · 실행: [각 코드 저장소 README](../../README.md#관련-저장소)

## 검증 전략

- [백엔드 테스트](https://github.com/deuktem-siru/backend#테스트): 단위·통합 테스트·Jacoco·미완성 Stub 검사. 결제는 `DeuktemsiruApplicationTests`와 `OrderPaymentIntegrationTest`(동시 주문 12건/재고 5개, Docker 없으면 스킵되므로 CI로 판정), prod 설정은 `ProdSafetyTest`(JWT 비밀값·시드 제외)로 확인한다.
- 운영 배포와 실기기는 [완료 기준](../features/01-requirements.md#완료-기준)으로 확인한다.

## 아키텍처 경계 및 API 계약 검증

- 백엔드 `CleanArchitectureTest`(패키지·포트·트랜잭션 경계)와 두 앱의 `CleanArchitectureTest`(domain·ViewModel의 data·UI·통신 참조 및 presentation의 `RetrofitClient.api` 직접 호출 금지)를 단위 테스트와 함께 실행한다.
- API 변경 시 [REST API 계약](../api/README.md)의 정상·권한 거부·오류 응답을 OpenAPI·컨트롤러·DTO와 대조한다.
