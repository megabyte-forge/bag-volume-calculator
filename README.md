# 봉투 부피 계산기 (Bag Volume Calculator)

평평한 직사각형 봉투의 최대 부피를 근사 계산하는 정적 웹 페이지입니다. v1.0.0은 웹 버전의 임시 최초 버전입니다.

## 실행 및 배포

- `index.html`을 브라우저로 열면 오프라인 실행됩니다.
- GitHub에 `bag-volume-calculator` 레포지토리를 만들고 `index.html`, `README.md`를 루트에 올립니다.
- Settings → Pages → Deploy from a branch → main → /(root) → Save.
- 예정 주소: https://megabyte-forge.github.io/bag-volume-calculator/

## 기능

- 4면 밀폐형 / 3면 밀폐형 동시 계산
- 가로와 세로 입력 단위 독립 지정: mm, cm, m, in, ft, yd
- L, mL(cc, cm³), mm³, dm³, m³, in³, ft³, yd³, 미국식 및 영국식 액량 단위
- 내부 기준 단위 cm, cm³. 중간 반올림 없이 결과 표시만 반올림.
- 4면형은 짧은 변을 w로 정렬. 3면형은 입력한 개방부 길이를 유지하며 가로가 더 길면 경고.
- 모바일 지원, 시스템 다크 모드, 외부 라이브러리 및 서버 불필요.

## 검증 기준

원본 스프레드시트의 40 × 49 cm: 4면형 약 16.40883283 L, 3면형 약 20.4276178 L.

## 출처 및 한계

- https://my-wikipedia.tistory.com/463
- https://en.wikipedia.org/wiki/Paper_bag_problem
- https://docs.google.com/spreadsheets/d/1pgnsdHzmJK7H9065eQNtsKORI9lIMmx9bmQ-hVMcZMU/edit

위 근사식을 독립 구현했으며 기존 엑셀 파일을 재배포하지 않습니다. 실제 용량은 봉투 재질, 접합부, 바닥 구조 등에 따라 달라질 수 있습니다. 3면형 식은 특히 거친 근사식입니다.
