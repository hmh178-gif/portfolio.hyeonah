# 박현아 · 데이터 분석 포트폴리오

제조·교육·인터넷 광고업 경영지원 부서에서 **8년 7개월간 매출·비용 정산과 월별 손익관리**를 맡아 왔습니다.
AX융합 데이터 분석·시각화 과정(300시간)을 수료한 뒤, 정산 실무에서 하던 대로 **결론을 내기 전에 지표 기준과 원자료부터 확인하는 분석**을 하고 있습니다.

- 최종 프로젝트 4팀 중 최우수상 (팀, 2026.10)
- 2026년 KAMIS 활용사례 공모전 참가상 (팀, 한국농수산식품유통공사, 2026.11)
- 전산회계 1급 · JLPT N1

---

## 🛠 Tech & Tools

| 구분 | 도구 |
|---|---|
| 데이터 분석 | `Python` `pandas` `NumPy` `SQL (DuckDB · 개인 프로젝트)` `Excel` |
| 통계 | `Mann-Whitney U` `OLS 회귀` |
| 시각화 · BI | `matplotlib` `Plotly` `Power BI (팀 프로젝트)` `HTML 대시보드` |
| 수집 · 자동화 | `공공데이터 API` `카카오 API` `Google Apps Script` |
| 노코드 ML | `Orange3` |
| 생성형 AI | `Claude` `GPT` `Gemini` — 수집·코드 작성 보조, 결과는 원자료와 대조해 확정 |

---

## 📌 대표 프로젝트

### 💰 B2B 매출의 실질 수익성 · 채권 회수 리스크 진단
`2026.08 · 개인` `Python` `pandas` `HTML 대시보드`

- 계약·청구·정산 등 7개 시트를 통합하고, 조인 전후 청구 1,349건이 같은지 확인해 누락·중복 0건 검증
- 마진율이 42.5%와 21.5%로 다르게 계산된 원인(매체집행액 미차감)을 찾아 실질 공헌이익률 기준으로 통일
- 매출 245억 원 중 실질 공헌이익률 21.5%, 미수·대손 채권 약 29.6억 원(청구액의 10.9%) 진단

🔗 [GitHub Repository](https://github.com/hmh178-gif/revenue-behind-the-numbers) · 🌐 [수익성 대시보드](https://statuesque-tarsier-977d2b.netlify.app/)

### 🥗 생활물가 기반 저속노화 식단 가격 · 영양 분석 (SLOWMATE) — 최우수상
`2026.09~10 · 4인 팀` `Python` `pandas` `Mann-Whitney U` `OLS 회귀`

- 담당: A파트 가격·영양 DB 구축부터 비용 비교·통계 검정까지 (팀원들은 가격 변동성·대체재·식단 추천 담당)
- 레시피 4.9만 건에 실제 물가를 연결해 "건강한 식단은 더 비싼가"를 검증
- 첫 결과는 +21%였으나, AI 점검에서 드러난 육류 가격 이상값을 83종 전수 대조로 10배 입력 오류 3건으로 확정·보정 → +3.2%로 통계적으로 유의하지 않음 (9개 시나리오 +2.3~3.8%)
- 팀은 교육과정 최종 프로젝트 4팀 중 최우수상, 2026년 KAMIS 활용사례 공모전 참가상 수상

🌐 [식단 추천 웹 서비스 (팀 결과물)](https://slowmate-team.github.io/slowmate/) · 📄 [발표 자료 PDF](https://drive.google.com/file/d/1Fmg-YxtZjuPfWSqz8_eNdfyXsg23-oiE/view?usp=sharing)

### 🛒 화장품 이커머스 구매 퍼널 · 장바구니 이탈 분석
`2026.08 · 2인 팀` `Python` `pandas` `Parquet`

- 담당: 가격대·장바구니 이후 행동·브랜드 심화 분석 (데이터 검증·전체 퍼널은 팀원 담당)
- 이벤트 로그 426만 건을 분위수 4개 가격대로 나눠 비교 — 고가 상품은 View→Cart 13.61%(최저), Cart→Purchase 17.88%(최고)
- 장바구니 이후 행동을 4유형으로 분류 — 무행동 종료 54.56%, Remove 후 구매 9.43%

🔗 [GitHub Repository](https://github.com/hmh178-gif/cosmetics-ecommerce-analysis)

### 🏬 마켓플레이스 셀러 운영 우선순위 분석 (Olist)
`2026.11 · 개인` `SQL` `DuckDB` `Python`

- SQL로 7개 테이블의 기준 단위를 먼저 확인 — 분할 결제 4,446행, 주문·결제 금액 불일치 380건, 리뷰 중복을 정리한 뒤 주문 단위로 결합
- 매출 상위 5%(148곳)가 매출의 52.9%, 배송 지연 시 1~2점 리뷰 비율 9.2% → 54.0%
- 매출 상위 5% 중 지연율이 평균(8.1%)을 넘는 셀러 72곳을 우선 관리 대상으로 선별 (매출 25.9%·지연 주문 31.7%)
- 한계: 2016~2018년 브라질 공개 데이터, 리뷰가 등록된 구매만 추출된 표본 · 배송 완료 주문 한정, 매출은 상품가 기준

🔗 [GitHub Repository](https://github.com/hmh178-gif/olist-marketplace-analysis)

### 📱 통신 3사 지원금 · 요금제 통합 비교 및 추천 도구
`2026.08 · 개인` `AI 활용 수집` `Python` `HTML`

- 구조가 다른 3사 데이터를 모델·용량 기준으로 매칭하고, AI 수집 결과를 원본과 대조해 "값 없음·수집 실패·해당 없음"을 구분
- 같은 기종의 3사 공통지원금이 같은 비율: 삼성 89%, 아이폰 35% (최대 38만 원 차이)
- 조건을 입력하면 24개월 총비용 기준으로 통신사·요금제를 추천하는 도구 제작

🔗 [GitHub Repository](https://github.com/hmh178-gif/telecom-plan-analysis) · 🌐 [지원금 분석 리포트](https://gentle-kangaroo-1a158f.netlify.app/) · 🌐 [요금제 맞춤 추천](https://splendid-pasca-639cda.netlify.app/)

### ☀️ 폭염 취약지역 · 무더위쉼터 사각지대 분석
`2026.07~08 · 4인 팀` `Power BI` `DAX` `Power Query` `Python`

- 담당: 주제 제안, 분석 구조 제안(수요·공급 분리, 인구 보정 지표), 폭염 데이터 전처리·전수 검증, Power BI 대시보드 2개 페이지
- 시군구 요약값 250개를 원자료와 대조해 제주시·서귀포시·세종시의 폭염 0일 오류를 수정
- 팀 공동 결론: 고령 수요 대비 쉼터가 부족한 사각지대 후보 37곳 (광역시 자치구 12곳)

🔗 [GitHub Repository](https://github.com/hmh178-gif/poakyoem) · 🌐 [분석 리포트 (종료 후 개인 재정리)](https://glowing-cheesecake-69eaaa.netlify.app/)

---

## 🗂 그 외 프로젝트

| 프로젝트 | 내용 | 링크 |
|---|---|---|
| 서울 소상공인 폐업 분석 (2인 팀) | 2024~2025년 폐업을 행정동·업종별로 분석. 폐업 건수 대신 폐업률로 기준을 다시 잡고, 점포가 없는 전자상거래업을 실점포 데이터와 대조해 제외 (본인 담당). 분모 오류는 팀원이 발견·교정 | [Repo](https://github.com/hmh178-gif/seoul-closure-analysis) · [리포트](https://unrivaled-pudding-b73361.netlify.app/) |
| 오늘, 카페에서 어떤 책을 읽을까? (개인) | 수집 202건을 Gemini로 라벨링하고 검수해 153권으로 정제, 상황 6개 × 감정 7개 추천 | [Repo](https://github.com/hmh178-gif/cafe-book-recommender) · [웹 서비스](https://incredible-donut-f7a98e.netlify.app/) |
| 혼삶 안심지도 · 서울 (개인) | 생활편의시설 14,288곳 지도. "24시간 약국"이 3곳뿐이라 "평일 매일 22시 이후 폐점"으로 기준을 바꿔 426곳 확보 | [Repo](https://github.com/hmh178-gif/solo-living-map-seoul) · [지도](https://spectacular-muffin-2a39e8.netlify.app/) |
| 정책브리핑 보도자료 대시보드 (실습) | 정책브리핑 보도자료를 수집해 부처별 현황을 시각화, CORS 제약을 Google Apps Script 웹앱 구조로 해결 | [Repo](https://github.com/hmh178-gif/policy-briefing-dashboard) |
| 오늘 하루, 어디서 뭐 할까? (실습) | 주소와 날씨 정보를 활용한 활동·장소 추천 웹앱 | [Repo](https://github.com/hmh178-gif/daily-pick) · [데모](https://daily-pick-project.netlify.app/) |

![Demo](./github_demo_8sec.gif)

---

## 📫 Contact
- Email: hmh178@naver.com
