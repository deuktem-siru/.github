# 득템시루 작업 지침

## 프로젝트 범위

마감 임박 식품의 예약과 매장 픽업을 다루는 문서 저장소다. 코드는 [관련 저장소](README.md#관련-저장소)인 `../backend/`와 `../android-app/`에서 관리한다.

## 작업별 참고 문서

<!-- doc-standard:start — check_docs.py --sync로 동기화한다. 이 구간은 직접 고치지 않는다. -->
작업 전 [요구사항](docs/features/01-requirements.md)과 [기술 구조](docs/architecture/01-architecture.md)를 순서대로 읽는다. 두 문서가 충돌하면 요구사항을 우선한다.

[문서 목차](docs/README.md)에서 작업에 필요한 자료를 찾고, 문서를 수정할 때는 [작성·관리 기준](docs/development/documentation.md)을 따른다.
<!-- doc-standard:end -->

화면은 [디자인](docs/features/02-design.md), 서버와 앱 연동은 [API 계약](docs/api/README.md), DB는 [데이터 모델](docs/architecture/02-data-model.md)을 확인한다.

## 변경 규칙

- 동작을 바꿀 때는 관련 명세를 먼저 갱신하고 테스트를 함께 수정한다.
- API 변경 시 백엔드와 구매자·판매자 앱의 호출부 및 모델을 함께 확인한다. DB 변경은 새 Flyway SQL로 관리한다.

## 실행과 검증

루트에서 `mise tasks`로 [작업 목록](mise.toml)을 확인하고 `mise run check`로 기본 검사를 실행한다.

서버와 앱의 실행 순서는 [시작하기](README.md#시작하기)를 따른다.

코드와 문서를 대조하고 변경한 서버·앱의 [테스트](README.md#테스트)는 각 코드 저장소에서 실행한다.

문서 변경 후 루트에서 `mise run docs`로 링크·제목·등록 여부를 확인한다.

## 완료 기준

[검증 기준](docs/development/01-verification.md)에 따라 실기기와 배포 환경에서 확인하지 않은 항목을 구분한다. 실행한 검사와 결과, 확인하지 못한 항목을 보고한다.
