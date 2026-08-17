# Mosco 위키

한 줄로 적으면 날짜·시각·카테고리가 알아서 붙는 캘린더 할 일 앱.
`7시 러닝`이라고 치면 오늘 19:00에 '운동' 카테고리로 들어간다.

iOS 17.0+ · SwiftUI + SwiftData · 1인 개발
· [App Store](https://apps.apple.com/app/id6796924940)
· [저장소](https://github.com/Mosco-KR/Mosco-iOS)

---

## AI 사용 보고서

이 앱은 대부분 AI와 함께 만들었다. 그 과정을 버전마다 측정해서, **어떤 작업 규칙이
실제로 재작업을 줄였는지 채점**하고 있다. 보고서는 기록이 아니라 하네스를 고치기 위한
것이다 — 읽고 나서 규칙이 안 바뀌면 그 보고서는 쓸 이유가 없었다는 뜻이다.

| 버전 | 내용 |
|---|---|
| [v1.1.0](AI-사용-보고서-v1.1.0) | 베이스라인. 규칙 R1~R7 도입 |

### 보고서 구성

MINOR 이상 릴리스마다 같은 다섯 절로 쓴다. 같은 자리에 같은 것이 있어야 버전 간
비교가 되기 때문이다.

| 절 | 다루는 것 |
|---|---|
| 1. 보고서 개요 | 목적 · 구성 · 대상 · 요약 |
| 2. 이전 사용 결과 | 적용돼 있던 하네스와 그 성적 |
| 3. 결과 분석 | 그 성적이 왜 그렇게 나왔나 |
| 4. 추후 사용될 하네스와 그 이유 | 앞으로 쓸 구성과 각각의 근거 |
| 5. 기대효과 | 무엇을 기대하며, 어떻게 성패를 가르나 |

---

## 하네스

### 규칙 · [CLAUDE.md](https://github.com/Mosco-KR/Mosco-iOS/blob/main/CLAUDE.md)

세션이 시작되면 자동으로 읽힌다. **각 규칙에는 담당 지표가 있고 버전마다 채점받는다.**
두 버전 연속 효과가 없으면 폐기한다 — 지켜지지 않는 문장을 문서에 남겨두지 않는 것이
이 체계의 요점이다.

| | 규칙 | 담당 지표 |
|---|---|---|
| R1 | 빌드가 통과하기 전에는 보고하지 않는다 | M3 빌드 실패율 |
| R2 | 바꾼 화면을 직접 열어본 뒤에 말한다 | M1 재지시율 |
| R3 | 다 됐다고 판정하는 것은 사람이다 | M1 · 검증 통과율 |
| R4 | 성능은 숫자 없이 말하지 않는다 | M4 감각 피드백률 |
| R5 | 목록은 쪼개고, 갈림길은 되묻고, 항목별로 돌려준다 | M2 배치 유발 배수 |
| R6 | 규범을 먼저 읽고, 어기게 되면 먼저 말한다 | M7 · M8 |
| R7 | 고친 로직 버그마다 회귀 테스트를 남긴다 | M10 회귀 테스트 수 |

### 절차 · 스킬

채점할 수 없지만 필요한 것들. 부를 때만 읽히므로 규칙을 짧게 유지할 수 있다.

| 스킬 | 내용 |
|---|---|
| `/intake` | 목록 쪼개기 → 갈림길 되묻기 → 백로그 기록 → 항목별 결과 반환 |
| `/handoff` | 검증 카드 — 어디서 / 무엇을 하고 / 통과 조건 / 실패 조건 |
| `/verify` | 회귀 체크리스트 |
| `/report` | 다음 보고서 쓰는 절차 |

### 원장

| | |
|---|---|
| [규칙 원장](https://github.com/Mosco-KR/Mosco-iOS/blob/main/docs/harness/rules.md) | 도입 시점 · 담당 지표 · 채점 이력 · 폐기 기록 |
| [지표 원장](https://github.com/Mosco-KR/Mosco-iOS/blob/main/docs/harness/metrics.tsv) | 버전별 지표 한 줄씩 |
| [추출 스크립트](https://github.com/Mosco-KR/Mosco-iOS/blob/main/tools/harness_report.py) | 지표 정의가 정규식으로 얼려 있다 |

---

## 이 체계의 두 가지 원칙

**하나. 채점할 수 없는 규칙은 넣지 않는다.**
담당 지표가 없으면 효과를 알 수 없고, 효과를 모르면 문서는 계속 늘고, 늘어난 문서는
아무도 안 읽고, 안 읽히는 문서는 규칙이 아니라 장식이다. 절차가 필요하지만 채점할 수
없는 것은 규칙이 아니라 스킬로 넣는다.

**둘. 정확한 정의보다 안 바뀌는 정의가 낫다.**
지표 정의는 노이즈를 품고 있다. 그래도 버전마다 같기만 하면 노이즈도 같은 크기로
들어가므로 추세는 살아 있다. 정의를 고치면 그 순간 이전 버전과 비교가 끊긴다 —
고쳐야 하면 스키마 번호를 올리고 전체를 다시 돌린다.

---

## 개발 문서

| 문서 | 내용 |
|---|---|
| [CONTRIBUTING.md](https://github.com/Mosco-KR/Mosco-iOS/blob/main/CONTRIBUTING.md) | 커밋 · 브랜치 · PR · 문서 갱신 규칙 |
| [RELEASING.md](https://github.com/Mosco-KR/Mosco-iOS/blob/main/RELEASING.md) | 버전 규칙 · 태그 · 릴리스 노트 쓰는 법 |
| [docs/TRAPS.md](https://github.com/Mosco-KR/Mosco-iOS/blob/main/docs/TRAPS.md) | 한 번씩 크게 시간을 쓴 플랫폼 함정 |
| [디자인 시스템](https://github.com/Mosco-KR/Mosco-iOS/blob/main/Mosco/App/Common/DesignSystem/README.md) | 색 · 컴포넌트 · 문구 규범 |
| [PRIVACY.md](https://github.com/Mosco-KR/Mosco-iOS/blob/main/PRIVACY.md) | 개인정보 처리방침 |
