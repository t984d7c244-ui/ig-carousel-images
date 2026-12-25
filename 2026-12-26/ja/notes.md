# 2026-12-26 (土) JA Reel notes

## Reel topic
米国ビッグイシュー: 米国の11月コアPCE物価が前年比3.4%(2023年以来の高さ)、7〜9月期GDP確定値は年率4.3%。利上げ観測が続くなか、円相場は1ドル=161円台。私のお金には: 1,000ドルの両替は、2026年の円高値152円の時より9,720円多く必要(試算)。

## Why it is current
- BEA「Personal Income and Outlays, November 2026」2026-12-23 8:30 EST 発表: PCE価格指数 前月比+0.1%・前年比+3.8%、食品・エネルギー除く(コア) 前月比+0.2%・前年比+3.4%。
- Q3 GDP 第3次推計 年率4.3%(据え置き)、2026-12-23(Investing.com 12/24, Babypips 12/23, 財経新聞 12/24)。
- 円相場: NHK 2026-12-23 18:11「午後5時時点の円相場は…1ドル＝161円72銭から73銭」/ 日銀 東京市場 17時 161.72-73 (fx261223.pdf)。
- 2026年の円の高値 152円: マネックス証券 吉田恒 2026-12-23「2026年は円の高値が152円にとどまり」。

## Hook / key number
- Kicker 「今週の米国と円相場」 / Headline 「私の海外旅行、高くなった?」 / 「+9,720円」 (count-up +4,860円 → +9,720円, 0.3s ease-out) / subline 「1,000ドルを両替する例」
- Frame 2: 1ドル=161円72銭。今年の円高値152円の時より、1,000ドルで9,720円多く必要 / Frame 3: 米国はコア物価3.4%で利上げ観測。ドル払いはカードの換算レートと手数料を確認
- Music: bgm-02 Media Right Productions - Jazz In Paris
- Python: 1000 * (161.72 - 152) = 9,720 (両替手数料・カード事務手数料は含まない。過去の比較で、予想ではない)

## Facts used (sources)
- BEA https://bea.gov/news/2026/personal-income-and-outlays-november-2026 (2026-12-23)
- NHK https://news.web.nhk/newsweb/na/nd-20261223de96430 (2026-12-23)
- 日銀 https://www.boj.or.jp/en/statistics/market/forex/fxdaily/fxlist/fx261223.pdf (17:00 161.72-73), fx261222.pdf (161.52-54)
- マネックス証券 https://media.monex.co.jp/articles/-/30764 (2026-12-23: 12月に一時162円台、2026年の円高値152円)
- マネックス証券 https://media.monex.co.jp/articles/-/30746 (2026-12-21)
- Investing.com https://za.investing.com/news/stock-market-news/us-weekly-economic-data-growth-holds-housing-and-sentiment-weaken-93CH-4643780 (12-24: core PCE highest since Oct 2023, Conference Board 92.2, MBA 30年固定 7.3%)
- Babypips https://babypips.com/news/daily-financial-forex-market-recap-2026-12-23 (USD/JPY ~161.84, 米10年債 ~5.02%, 新築住宅販売 56.2万件)
- 財経新聞 https://www.zaikei.co.jp/article/20261224/884282.html (2027年の追加利上げ観測)

## Unconfirmed (do not use without checking)
- 1年前(2025年12月下旬)のドル円の正確な終値(マネックスでは155〜157円台)。日銀の2025年分の一次資料は未読
- 「3年ぶり高水準」(みんかぶ見出し)は本文未読。2023年10月以来はInvesting.com
- 12/24〜26の円相場・米国株の終値は未確認

## Material for tomorrow's carousel
- Cover: 「私の1,000ドル、いくら高い?」 + 「+9,720円」 / 「1,000ドルを両替する例」 (再確認: その日の円相場で更新)
- Slide 2: 1ドル161円72銭(12/23 17時)。今年の円高値152円より1,000ドルで9,720円多く必要
- Calculation: 金額×(今のレート−152円)。表: 100ドル 972円 / 500ドル 4,860円 / 1,000ドル 9,720円 / 3,000ドル 29,160円 (python x*9.72)
- Background: コアPCE 3.4%(10月3.3%)、PCE 3.8%(10月3.9%)、GDP 4.3%、新築住宅販売 前月比-11.1%、MBA 7.3%
- なぜ重要か: 米国の物価が下がらない→利上げ観測→ドル建て資産の円換算・海外での支払いに影響。ただしマネックスは160円超の円安は金利差では説明しにくいと指摘(断定しない)
- 今後の注目点(日付のみ): 次のPCE 2027-01-28(BEA)、FOMC・日銀会合の日程は要確認
- 私のお金には: カードの海外事務手数料(各社で約1.6〜3%程度→要確認)、NISAの米国株ファンドは円建て評価額が為替で動く(予想しない)
- Checklist: カードの換算レート / 海外事務手数料 / 両替の手数料 / 外貨建て資産の割合

## Today's carousel (2026-12-25 Reel topic: 短プラ引き上げ)
- 再確認: LIMO 2026-12-20 (三菱UFJ・みずほ 2.625%→2.875%, 改定日2027-02-01)、りそな銀行 2026-11-02 告知 (9/24発表の短プラ引上げを2027-04-01からローン基準金利に反映)
- 三菱UFJ・みずほの一次PDFは今日は取得できず(昨日のnotesで確認済み)。三井住友の短プラは未確認のため不使用
- 計算: 残高×0.25% (100万 2,500 / 300万 7,500 / 500万 12,500)、300万円・5年・元利均等 2.50% 53,242円 / 2.75% 53,573円 (差331円、総返済差19,881円)
