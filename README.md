# 봉투 부피 계산기 (Bag Volume Calculator)

평평한 직사각형 봉투의 최대 부피를 근사 계산하고 원통형 부피를 계산하는 웹 계산기입니다.

## 계산기 바로가기

[봉투 부피 계산기 실행](https://megabyte-forge.github.io/bag-volume-calculator/)

## 주요 기능

- 4면 밀폐형 / 3면 밀폐형 / 원통형 동시 계산
- 가로와 세로 입력 단위 독립 지정: mm, cm, m, in, ft, yd
- 결과 단위 최대 5개 동시 선택: +단위 추가 / -단위 삭제
- L, mL(cc, cm³), m³, mm³, dm³, in³, ft³, yd³, 미국식 및 영국식 액량 단위
- 가로·세로는 입력 순서 그대로 계산 (자동 교환 없음)
- 원통형은 가로를 지름, 세로를 높이로 계산
- 결과 그림에 입력한 길이와 단위를 실시간 표시
- 모바일 및 시스템 다크 모드 지원

## 검증 기준

40 × 49 cm 기준: 4면형 약 16.40883283 L, 3면형 약 20.4276178 L, 원통형 약 61.57521601 L.

## 출처

- [기존 봉투 부피 계산기](https://my-wikipedia.tistory.com/463)
- [Wikipedia — Paper bag problem](https://en.wikipedia.org/wiki/Paper_bag_problem)
- [기존 계산용 스프레드시트](https://docs.google.com/spreadsheets/d/1pgnsdHzmJK7H9065eQNtsKORI9lIMmx9bmQ-hVMcZMU/edit)

## 참고 사항

봉투 계산은 수학적 근사식이며 실제 용량은 재질, 접합부, 바닥 구조에 따라 달라질 수 있습니다. 특히 3면형이나 가로가 세로보다 긴 봉투는 근사 오차가 클 수 있습니다. 양의 유한한 부피를 계산할 수 없는 경우 —로 표시합니다.
