# 2027-01-02 (토) 릴스 노트

## 오늘 릴스 주제
미국 이슈 × 내 지갑(토): 2026년 S&P500 달러 기준 +6.14%, 그런데 원·달러 환율이 1,439.0원 → 1,325.9원(−113.1원, −7.9%)으로 내려 환노출 미국 ETF 투자자의 원화 수익은 약 −2.2%.
(지난 토요일 12/26 릴스는 근원 PCE 3.4%, 12/30 미국 주식 양도세와 다른 각도)

## 왜 지금인가
2026년 마지막 거래일(한국 12/31, 미국 12/31 현지) 연간 결산 보도.
- 자본시장뉴스 2026-12-31 17:25 https://www.jabon.co.kr/news/articleView.html?idxno=10898 (주간 종가 1,325.9원, 전년 말 1,439.0원, 113.1원·7.9% 하락, 연평균 1,429.66원 역대 최고)
- OBC 더원방송 2026-12-31 17:53 https://www.theonetv.kr/news/articleView.html?idxno=258754 (1,325.9원, 전년 마지막 정규장 1,439.00원, 113.10원↓)
- 한국경제TV 2026-12-31 16:29 https://www.wowtv.co.kr/NewsCenter/News/Read?articleId=A202612310066 (연중 최고 6/5 1,561.5원)
- 제민일보 2027-01-01 11:57 https://www.jemin.com/news/articleView.html?idxno=856727 (S&P500 7,265.61, 연간 +6.14%, 나스닥 +5.38%, 다우 +3.03%)
- 더페어 2027-01-01 10:14 https://www.thefairnews.co.kr/news/articleView.html?idxno=99561 (S&P500 6.1%, 서학개미 순매수 1위 SOXL 연간 −19.8%)

## 템플릿
T0 대비형 (index = (1/2 − 12/27) % 3 = 0). 흔한 계산 "+61만 원"(1,000만 × 6.14%) → 0.30초 줄긋기 50% → 0.38초 100% → 0.50초 실제 "−22만 원", 3% 줌

릴스 배경: 사진

## 훅
- 대상: 미국 ETF(환노출)에 1,000만 원 넣어 둔 직장인
- kicker "2026년 결산", 헤드라인 "미국 ETF 1,000만 원, 작년 수익은?", 흔한 계산 "+61만 원"(줄 긋기), 숫자 "−22만 원", 서브 "S&P500·환노출 예시"
- 계산(python): 흔한 계산 1,000만 × 6.14% = 61.4만 원 / 실제 1,000만 × 1.0614 × (1,325.9 / 1,439.0) = 977.98만 원 → −22.0만 원 (−2.2%)
- 가정: 2025년 말 종가 시점에 1,000만 원, S&P500 가격지수와 서울 외환시장 주간 종가만 반영, 배당·수수료·세금·ETF 추적오차 제외. 환헤지(H) ETF는 해당 없음

## 저장할 것 (3번째 장)
원화 수익률 = (1 + 지수 수익률) × (1 + 환율 변화율) − 1 = 1.0614 × 0.9214 − 1 = −2.2%

## 공유 대상
미국 ETF 모으는 친구

## 음악
bgm-09 TrackTribe - The Thought of You

## 사진
릴스(오늘 주제: 미국 ETF·환율, 모두 사람·얼굴·로고·눈에 띄는 글자 없음 확인, 지폐는 인물 없는 면만):
- reel-01: https://www.pexels.com/photo/financial-chart-analysis-on-dark-background-38782895/ (id 38782895, 어두운 차트) 0.62
- reel-02: https://www.pexels.com/photo/close-up-shot-of-dollar-bills-10149291/ (id 10149291, 달러 지폐 뒷면) 0.64
- reel-03: https://www.pexels.com/photo/high-angle-view-of-manhattan-skyscrapers-illuminated-at-dusk-new-york-city-ny-usa-23653083/ (id 23653083, 맨해튼 야경) 0.64
- reel-04: https://www.pexels.com/photo/illuminated-skyline-of-manhattan-at-night-new-york-city-new-york-usa-18325210/ (id 18325210, 맨해튼 강변 야경) 0.66
캐러셀(어제 주제: 1주택자 전세대출 보증비율, 8장):
- slide-01: https://www.pexels.com/photo/a-building-with-windows-lit-up-at-night-17726312/ (id 17726312, 야간 아파트 외관) 0.62
- slide-02: https://www.pexels.com/photo/empty-interior-with-white-walls-and-wooden-floor-7865621/ (id 7865621, 빈 복도·거실) 0.66
- slide-03: https://www.pexels.com/photo/windows-of-apartments-in-evening-16816328/ (id 16816328, 저녁 아파트 창문) 0.62
- slide-04: https://www.pexels.com/photo/view-of-an-empty-living-room-5353880/ (id 5353880, 빈 거실) 0.66
- slide-05: https://www.pexels.com/photo/modern-apartment-building-at-night-with-balcony-lighting-36183756/ (id 36183756, 야간 발코니 아파트) 0.62
- slide-06: https://www.pexels.com/photo/stack-of-carton-boxes-on-floor-in-rented-house-7203701/ (id 7203701, 이사 상자) 0.64
- slide-07: https://www.pexels.com/photo/empty-living-room-6835103/ (id 6835103, 빈 거실) 0.66
- slide-08: https://www.pexels.com/photo/pile-of-brown-empty-boxes-in-the-corner-of-the-room-7203702/ (id 7203702, 방 구석 상자) 0.64

## 내일(일) 캐러셀 재료 (오늘 릴스 확장)
- 2번째 장 훅: "지수는 +6.14%, 내 계좌는 −2.2%" 또는 "환율 113원이 61만 원을 지웠어요"
- 계산 근거: 1,000만 × 1.0614 = 1,061.4만(달러 기준 가치 증가) → × 1,325.9/1,439.0 (0.92140) = 977.98만 원 → −22.0만 원
- 표 (구분 | 달러 기준 | 원화 기준, 1,000만 원 예시): S&P500 +6.14% | 약 −2.2% (−22만 원) / 나스닥 +5.38% | 1.0538×0.9214−1 (python으로 계산해서 넣기) / 다우 +3.03% | 1.0303×0.9214−1 (python)
- 조건·예외: 환헤지(H) ETF는 환율 영향을 대부분 줄임(헤지 비용 별도) / 배당 포함 총수익은 더 높음 / 국내 상장 ETF는 기준가 산정 시점 환율이 다를 수 있음 / 연중 최고 1,561.5원(6/5, 한국경제TV) → 사는 시점에 따라 결과가 크게 다름 / 연평균 환율 1,429.66원(역대 최고, 자본시장뉴스)
- 체크리스트: ① 내 ETF 이름에 (H) 있는지 ② 앱 수익률이 원화 기준인지 ③ 매수 시점 환율 확인 ④ 수익률 볼 때 환율 변화율 같이 보기
- 금지: 환율·지수 전망, 환헤지/환노출 중 어느 쪽이 낫다는 권유, 특정 ETF 추천

## 오늘 캐러셀
2027-01-01 릴스(1주택자 전세대출 보증 2,000만 원 감소, 수도권 2억 원 예시) 확장, 8장.
재확인(오늘): 정책브리핑(금융위) 2026-08-21 https://www.korea.kr/news/policyNewsView.do?newsId=148970396 (비거주 1주택자 신규·연장 제한, 예외 목록) / 이투데이 2026-12-26 https://www.etoday.co.kr/news/view/2665040 (80→70, 90→80, 무주택자 유지, 2억 예시) / 시대신문 2026-12-29 https://www.sidae.com/article/2026122814294973024 (비거주 여부와 관계없이 축소, 세 조건 모두) / KB Think https://kbthink.com/realestate/basics/8-13-housing-loans.html
- 어제 이후 바뀐 점: 새 발표 없음. 시대신문만 보도한 "2026년 말까지 갱신계약 체결 시 종전 규정"은 단일 출처라 캐러셀에서 뺌
- 계산(python): 2억 × 0.8 = 1.6억, × 0.7 = 1.4억, 차이 2,000만 / 은행 부담 4,000만 → 6,000만
