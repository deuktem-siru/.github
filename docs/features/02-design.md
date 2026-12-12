# 디자인 기준 — 득템시루 Android

[문서 안내](../../README.md#관련-문서)

Opaque Liquid / Soft Relief 스타일의 native Android XML 디자인 기준이다.

- 표면·깊이: 불투명 배경 `#F2F4F6`, 카드 `#FFFFFF`(블러·투과·전체 alpha 축소 없음; 구매자 다크 테마도 불투명 전환). 상/좌 밝은 가장자리와 하/우 음영(오프셋 1dp/2dp, inset 0.5dp/하단 1dp, elevation 1dp, 라이트 `#EBEEF2` / 강조 `#E1E6EC`).
- 형태·간격·텍스트: 카드 28dp, 입력·주요 버튼 18dp, 중간 컴포넌트 20dp, 탐색 필(pill) 형태. 4dp 기준, 화면 여백 20dp, 섹션 간격 24dp. 시스템 sans-serif(본문 `#191F28`, 보조 `#333D4B`, 설명 `#596579`). 기존 ripple·disabled·loading을 유지한다.
- 브랜드 팔레트(`res/values/{colors,dimens}.xml`): 원색 `brand_orange` `#ED6C00`(런처 아이콘 공통, 흰 글자 대비 3.11:1이라 작은 글자 면 제외), UI 기본 `primary`/`primary_fixed` `#B64E00`(대비 5.15:1, 주요 버튼·배지·차트·강조 텍스트), `primary_light` `#FFF0E3`(글자 `#351500`), `primary_dark` `#843B00`. 구매자 다크 모드는 강조 `#FFB77D`(글자 `#4D2200`), 컨테이너 `#843B00`(글자 `#FFF0E3`), 고정 브랜드 면 `#B64E00`. 시루 그린 및 성공/경고/오류 색상을 유지한다.

## 탐색, 고정 작업 및 복구

- 하단 탐색·고정 작업 바: 높이 80dp, 좌우 16dp, 하단 12dp + 시스템 안전 영역, 필 형태. 탐색은 흰색→`#F9FAFC`·elevation 2dp이며 스크롤 뷰가 바 뒤까지 확장된다. 플로팅 작업 바는 패딩 12dp·elevation 8dp(내부 버튼 2dp)로 표시한다.
- 우선순위·복구: 요약 카드와 작업 진입을 분리하고, 빈 목록·검색 없음·실패·로딩마다 다음 행동을 제공한다. 동사형 버튼 라벨을 일관되게 쓰고 오류 시 입력값을 보존하며 중복 저장을 막는다.

## 검증

[Android 빌드](https://github.com/deuktem-siru/android-app#시작하기)와 [테스트](https://github.com/deuktem-siru/android-app#테스트)로 컴파일·Debug APK·회귀 검사를 확인하고, 간격·대비·안전 영역은 에뮬레이터·기기에서 확인한다.
