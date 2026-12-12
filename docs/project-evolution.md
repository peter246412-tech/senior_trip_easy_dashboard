# 프로젝트 발전 과정 (Project Evolution)

기준일: 2026-12-12. [프로젝트 소개](../README.md) · [기말 기록](portfolio/final-project/README.md)

이 문서는 기존 개발 이력 위에 기말 프로젝트의 문제 정의와 사업 전략을 연결합니다. **작동하는 코드, 탐색 인터뷰에서 도출한 해석, 실험 설계, 계약 전 사업 가정은 서로 다른 종류의 결과물**입니다.

## 발전의 중심 질문

```mermaid
flowchart LR
    A[여행상품 비교] --> B[부모님 조건의 의사결정 지원]
    B --> C[예약 이전 선택 기준 분석 · 계획]
    C --> D[미충족 수요 검증 · 계획]
    D --> E[국내외 여행사 공동 상품 기획 · 계획]
```

초기에는 여러 여행사 정보를 모아 비교하는 데 집중했습니다. 기말에는 정보가 많아도 부모님의 실제 이동·휴식 가능성을 판단하기 어렵다는 문제로 좁혔습니다. 이후 고객이 선택한 조건과 찾지 못한 상품의 조합을, 검증을 거쳐 공동 상품 기획에 활용하는 방향으로 확장했습니다.

## Phase 1–6: 기획과 구현의 발전

| 단계 | 바뀐 질문 | 결과물 | 근거와 한계 |
| --- | --- | --- | --- |
| Phase 1 · 비교 MVP | 가격 외에 무엇을 같은 기준으로 보여줄까? | 선호 입력·규칙 기반 추천·비교·부모님용 화면 | 실제 코드와 테스트 존재. 데이터는 일부 조사·일부 가상 |
| Phase 2 · 고객 발견 | 자료가 많은데 왜 선택하지 못할까? | 탐색 인터뷰를 통해 판단 기준 부족이라는 문제 도출 | 팀이 제공한 기말 자료의 정성 요약. 표본 수·실시일·원문은 공개 근거로 확인하지 않음 |
| Phase 3 · 의사결정 지원 | 부모님과 선택자의 불안을 어떻게 줄일까? | 보행·휴식·쇼핑·추가비용·취소 불안과 UX 전략 정리 | 노쇼핑 선택·배상 서약은 시안/계획. 기존 이동·비교 기능과 구분 |
| Phase 4 · 행동 검증 | 실제 비교와 선택 행동이 바뀔까? | 20명 교차 실험·판정 기준·개선 계획 | 실행 전; 만족도나 전환율 성과 없음 |
| Phase 5 · 국내 B2B2C | 예약 성사와 수익을 어떻게 연결할까? | 노랑풍선 우선 협의 후보·CPS 가정 | 계약·정산 연동·매출 없음 |
| Phase 6 · 글로벌 공동 기획 | 무엇이 선택되지 않았는가를 상품 설계에 쓸 수 있을까? | 일본 진입·HIS 등 채널·한국관광공사·현지 운영사 협력 모델 | 협약·고객 데이터 분석·현장 검증 전 |

Phase 번호는 기획의 발전 구조입니다. 인터뷰나 사업 구상의 실제 수행 날짜를 Git 커밋 날짜로 대신하지 않습니다.

## Git으로 확인한 개발·기록 이력

아래 날짜는 해당 커밋의 저장 날짜(Asia/Seoul)이며 모든 활동의 시작·종료일을 뜻하지 않습니다. 기존 커밋은 삭제하거나 재작성하지 않습니다.

| Git 날짜 | 커밋 | 확인 가능한 변화 |
| --- | --- | --- |
| 2026-10-10 | [643d6ba](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/643d6ba) | 비교 MVP·접근성 중심 UI 구축 |
| 2026-10-10 | [e9e4564](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/e9e4564) | 여행이지 / TripEasy 브랜드 심볼 적용 |
| 2026-10-11 | [3cb5a16](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/3cb5a16) | PostgreSQL 마이그레이션·Vercel용 구성 준비; 실제 DB 운영 성과와 구분 |
| 2026-10-13 | [0f59e9b](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/0f59e9b) | 일본 시연과 글로벌 사업 범위 구분·데이터 근거·비교 흐름 개선 |
| 2026-10-13 | [e5b335a](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/e5b335a) | 자연스러운 비교 문장·동점 상품 차이 표시 |
| 2026-10-13 | [edd0680](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/edd0680) | 실제 데이터와 분리된 식사·기온 예시, 유효 예보 우선 처리 |
| 2026-10-13 | [d4e45f6](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/d4e45f6) | 추천 카드 줄바꿈·반응형·정보 배치 개선 |
| 2026-10-19 | [c1e8279](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/c1e8279) | 실제 일본 사진·초기 발표 대본·최신 MVP 보관 |
| 2026-10-19 | [b88ebe2](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/b88ebe2) | `presentation`에 DB 없는 발표용 배포 소스 분리 |
| 2026-11-10 | [b5c469d](https://github.com/peter246412-tech/senior_trip_easy_dashboard/commit/b5c469d) | 수업·SVC 지원·기말 준비 기록 연결 |
| 2026-12-12 | 이번 문서 개정 | 제공된 27쪽 기말 발표 자료와 대본을 공개 가능한 전략 문서로 정리. 새 서비스 기능 배포는 없음 |

## 공모전과 기말의 관계

[SVC Seoul AI 해커톤](portfolio/competitions/svc-seoul-ai-hackathon.md)은 기존 MVP를 기반으로 지원했으며 **미선정**으로 기록되어 있습니다. AI 일정 구조화·가족 선호 조율·예약 전 확인 지원은 당시 제안 사항이며 수상·선정·완성된 AI 엔진으로 표현하지 않습니다.

이번 기말 문서는 기존 [포트폴리오](portfolio/README.md)와 [기말 기록 공간](portfolio/final-project/README.md)을 갱신합니다. 기존 초기 발표 원문과 시점별 QA 기록은 남겨, 당시의 구현과 이후 방향을 함께 확인할 수 있도록 합니다.

## 무엇을 배웠고 무엇이 남았는가

- 정보를 많이 수집하는 것보다 비교 단위·근거·누락 처리 기준을 먼저 만드는 것이 제품의 출발점입니다.
- 설명 가능한 규칙 기반 추천은 AI 고도화 전 평가 기준선(Baseline)으로 남길 수 있습니다.
- 개별 고객의 걱정은 문제의 신호이며 시장 규모·유료 구매·행동 변화의 검증을 대체하지 않습니다.
- 실제 예약 링크는 제휴가 아니고, 클릭은 예약·정산이 아니며, 빈 검색 결과는 구매 의사의 입증이 아닙니다.
- 다음 단계는 신규 기능 나열보다 [고객 행동 실험](validation-plan.md), 데이터 정확성 확인, 계약 가능한 운영 구조의 검증입니다.
