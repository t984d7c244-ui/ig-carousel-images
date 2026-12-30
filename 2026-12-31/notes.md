# 2026-12-31 (목) 릴스 노트

## 오늘 릴스 주제
세금(목): 정부 소득세 과세표준 구간 조정안 + 식대 비과세 확대. 총급여 5,000만 원 직장인 1년 세 부담 약 19만 원 감소(정부 추산, 지방소득세 포함). 2027년 소득분, 국회 법 개정 후 확정.
(지난 목요일 12/24 연금저축 세액공제, 12/17 ISA 배당 비과세와 다른 각도)

## 왜 지금인가
2026-12-29 임광현 대통령비서실장 춘추관 브리핑 '월급방위대' 1호 과제 발표, 12/30 재정경제부 설명 자료.
- 아시아경제 2026-12-29 14:45 https://view.asiae.co.kr/article/2026122914455342426
- 이투데이 2026-12-29 15:14 https://www.etoday.co.kr/news/view/2666433
- 전자신문 2026-12-29 14:36 https://www.etnews.com/20261229000345
- 헤럴드경제 2026-12-30 19:44 https://biz.heraldcorp.com/article/10984636
- 톱스타뉴스 2026-12-30 08:19 (12/30 기준 소득세법 개정 절차 미완료) https://www.topstarnews.net/news/articleView.html?idxno=16313336
- 위키트리 2026-12-30 https://www.wikitree.co.kr/articles/1187709

## 템플릿
T1 카운트업형 (index = (12/31 − 12/27) % 3 = 1). −10 → −11 → −13 → −15 → −17 → −19만 원, 3% 줌

릴스 배경: 사진

## 훅
- 대상: 연봉(총급여) 5천만 원 직장인
- kicker "29일 정부안 발표", 헤드라인 "연봉 5천 직장인, 세금은?", 숫자 "−19만 원", 서브 "총급여 5천만 원 1년 감세액"
- 계산: 정부 추산 과표 조정 9만 9,000원 + 식대 9만 4,000원 = 약 19만 원 (이투데이). 직접 검산(python): 6% 구간 100만 원 늘어남 × (15%−6%) = 9만 원 × 1.1 = 9.9만 원 / 식대 추가 비과세 60만 원 × (1−근로소득공제율 5%) × 15% × 1.1 = 9.4만 원

## 저장할 것 (3번째 장)
✓ 2027년 소득분부터 ✓ 식대 월 25만 원 받는지 ✓ 국회 통과 확인

## 공유 대상
식대 받는 회사 동기

## 음악
bgm-07 Silent Partner - Summer Smile

## 사진
릴스(오늘 주제: 월급·세금·식대):
- reel-01: https://www.pexels.com/photo/a-calculator-and-a-magnifying-glass-beside-documents-7821688/ (id 7821688, 계산기·돋보기·서류) 네이비 0.64
- reel-02: https://www.pexels.com/photo/counting-bills-accountant-table-with-glasses-and-calculator-top-view-16098002/ (id 16098002, 노트북·계산기) 0.66
- reel-03: https://www.pexels.com/photo/nutritious-food-on-lunch-box-13048837/ (id 13048837, 도시락) 0.62
- reel-04: https://www.pexels.com/photo/pen-on-top-of-a-planner-7439132/ (id 7439132, 플래너) 0.66
캐러셀(어제 주제: 미국 주식 양도세):
- slide-01: https://www.pexels.com/photo/photo-of-skyline-at-night-3075993/ (id 3075993, 뉴욕 야경) 0.58
- slide-02: https://www.pexels.com/photo/multiple-graphs-on-a-laptop-screen-6770610/ (id 6770610, 차트 화면) 0.58
- slide-03: https://www.pexels.com/photo/monitor-with-data-on-stock-exchange-on-screen-5831251/ (id 5831251, 차트 모니터) 0.60
- slide-04: https://www.pexels.com/photo/laptop-with-graphs-on-the-screen-7108044/ (id 7108044, 차트 노트북) 0.68
- slide-05: https://www.pexels.com/photo/coins-scattered-on-wooden-surface-7063762/ (id 7063762, 동전·저금통) 0.58
- slide-06: https://www.pexels.com/photo/new-york-cityscape-at-night-5388246/ (id 5388246, 뉴욕 야경 강변) 0.58
- slide-07: https://pexels.com/photo/office-tools-on-wooden-table-6368835/ (id 6368835, 노트·계산기) 0.64
- slide-08: https://www.pexels.com/photo/eyeglasses-notebook-and-calculator-8276240/ (id 8276240, 노트·안경·계산기) 0.66
모두 사람·로고·눈에 띄는 글자 없음 확인.

## 내일(금) 캐러셀 재료 (오늘 릴스 확장)
- 2번째 장 훅: "과표 5,300만 원 넘으면 누구나 39만 6,000원" 또는 "식대 안 오르면 식대 몫은 0원"
- 과표 구간 (현행 → 정부안): 6% ~1,400만 → ~1,500만 / 15% 1,400만~5,000만 → 1,500만~5,300만 / 24% 하한 5,000만 → 5,300만, 상한 8,800만 그대로
- 계산 근거: 6% 구간 확대 100만 원 × 9%p = 9만 원 / 15% 구간 확대 300만 원 × 9%p = 27만 원 / 과표 5,300만 원 이상 최대 36만 원, 지방소득세 포함 39만 6,000원
- 식대 비과세 월 20만 → 25만 원(연 60만 원 추가). 회사가 식대를 25만 원 줘야 효과
- 표 (총급여 | 과표 조정 | 식대 | 합계, 지방소득세 포함, 정부 추산): 5,000만 | 9.9만 | 9.4만 | 19만 / 8,500만 | 39.6만 | 15만 | 55만 / 1억 | 40만 | 15만 | 55만 (헤럴드: 1억 경감률 6%, 8,500만 8%, 5,000만 12%)
- 조건·예외: 정부안, 국회 소득세법 개정 필요(12/30 기준 미완료) / 2027년 소득분 → 2028년 초 연말정산 / 면세자(근로자 32.5%, 아시아경제)는 효과 없음 / 연봉 1억 2,000만 원 초과 근로소득세액공제 한도 축소 검토(확정 아님) / 과표는 2년마다 조정 검토
- 체크리스트: ① 내 과표 구간 확인(원천징수영수증) ② 식대 월 얼마 받는지 ③ 국회 통과 소식 확인 ④ 2028년 초 연말정산에서 반영 확인
- 금지: 확정된 것처럼 쓰기, 정치적 평가

## 오늘 캐러셀
2026-12-30 릴스(미국 주식 수익 500만 원, 세금 55만 원) 확장, 8장.
재확인: 한국경제 2026-12-27 https://www.hankyung.com/article/2026122736816 (250만 원 공제 후 22%, 확정 손익 기준, 증권사 합산, 미국 상장 ETF 포함, 1,000만 원 → 165만 원, 500만 원 손실 통산 → 55만 원, 내년 5월 신고)
한국경제TV 2026-12-25 https://www.wowtv.co.kr/NewsCenter/News/Read?articleId=A202612250070 (평가손실 미반영, 1,500만 원 → 275만 원)
뉴시스 12/26 기사는 오늘 재조회 실패(어제 노트에 기록). 어제 이후 바뀐 점: 올해 정산 마감(미국 현지 29일 거래분)이 지남.
계산(python): (500−250)×22%=55 / (1,000−250)×22%=165 / (1,500−250)×22%=275 / 165−55=110
