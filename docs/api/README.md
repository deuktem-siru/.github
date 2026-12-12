# REST API 계약

- **진입점·원본**: 기본 경로는 `/api/v1`이며 Scalar(`/docs`)와 OpenAPI(`/v3/api-docs`)는 [백엔드 README](https://github.com/deuktem-siru/backend#사용-방법)에 따라 접속한다. 상세 경로·스키마 원본은 [컨트롤러](https://github.com/deuktem-siru/backend/tree/main/src/main/kotlin/com/deuktemsiru/adapter/inbound/web)·[DTO](https://github.com/deuktem-siru/backend/tree/main/src/main/kotlin/com/deuktemsiru/application)·[보안/예외 처리기](https://github.com/deuktem-siru/backend/tree/main/src/main/kotlin/com/deuktemsiru)다.
- **인증·권한**: 인증 경로는 `POST /api/v1/auth/kakao/login`, `POST /api/v1/auth/refresh`(개발 전용 디버그 로그인 포함, 만료·로그아웃은 [회원과 권한](../features/01-requirements.md#회원과-권한))다. 일반 요청은 무세션 Bearer JWT(`SELLER` 판매자 업무, `CONSUMER` 장바구니·주문·찜 및 소유권 검사)를 쓰고, `/api/v1/admin/**`는 `X-Admin-Token`을 사용한다.
- **응답·오류**: JSON 응답은 `ApiResponse<T> = {code, message, data}`이며 HTTP 상태를 먼저 판정한다(찜 생성 HTTP 201의 본문 `code` 200, 인증 필터의 빈 본문 오류 주의).

[기술 구조](../architecture/01-architecture.md) · [검증 기준](../development/01-verification.md)
