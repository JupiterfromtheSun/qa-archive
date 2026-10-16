# Global / i18n QA

다국가 서비스에서 반복되는 국제화·현지화 검증 방법을 재사용 가능한 QA 자산으로 정리합니다.

이 영역은 과거 국제화 평가 테스트 경험을 기반으로, 현대적인 웹·커머스 서비스에서도 사용할 수 있도록 일반화한 체크리스트와 테스트 데이터를 다룹니다.

## Assets

### [Internationalization QA Checklist](./i18n-checklist.md)

Unicode, IME, locale convention, localizability, 정렬/검색, 웹·커머스까지 포함한 공통 국제화 QA 체크리스트입니다.

### [Locale Conventions Reference](./locale-conventions.md)

날짜, 시간, 타임존, 숫자, 통화, 주소, 전화번호, 단위 등 locale-dependent 데이터를 테스트할 때 참고할 수 있는 QA 관점의 레퍼런스입니다.

### [Collation and Search QA Guide](./collation-and-search.md)

대소문자, 악센트, 전각/반각, Kana, mixed-script, emoji 등 locale-aware 정렬·검색·필터링을 검증하기 위한 가이드입니다.

### [Multilingual Test Data Guide](./test-data.md)

Latin, Cyrillic, CJK, 한글, Kana, 베트남어 diacritics, Emoji 등을 포함한 재사용 가능한 테스트 데이터 설계 가이드입니다.

## Principles

- Translation testing과 internationalization testing을 구분합니다.
- 국가명만으로 기대 결과를 결정하지 않고 language / region / script 단위로 봅니다.
- UI 표시뿐 아니라 input → persistence → search/filter → sort → API → export/import 흐름 전체를 검증합니다.
- 공개 저장소에는 production data나 회사 내부 정보 대신 synthetic/public examples만 사용합니다.
- 역사적 레퍼런스는 risk discovery에 활용하고, 실제 기대값은 현재 서비스의 locale implementation 및 최신 CLDR/ICU/ISO 계열 기준과 교차 확인합니다.

## Planned Expansion

- Commerce-specific i18n checklist
- Address / currency / timezone validation matrix
- RTL / Bidirectional testing guide
- Unicode normalization test cases
- API-focused global QA examples
