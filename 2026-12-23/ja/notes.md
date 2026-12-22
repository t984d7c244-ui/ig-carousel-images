# 2026-12-23 (水) JA Reel notes

## Reel topic
新NISA: 利益100万円にかかる税金は課税口座なら約20.3万円(20万3,150円)、NISA口座なら0円。年末の売買前に、使う口座(NISAか特定口座か)と証券会社の年末の締切日を確認。

## Why it is current
2026年のNISA枠の年内締切が迫る(国内株は受渡日基準の証券会社で12月28日(月)約定が最後、投資信託・外国株はそれより早いことがある: LIMO/Yahoo!ファイナンス 2026-11-17)。12月18日に令和9年度与党税制改正大綱が決定(自民党 2026-12-18)。年間360万円・総額1,800万円の枠組みは変わらず、売った枠を同じ年に戻す案は大綱に記載なし(ブログ2件の読み: kake-kabumoney 2026-12-22, m-assets 2026-12-18更新。一次資料PDFは未確認なのでReelには入れていない)。

## Hook / key number
- Kicker 「今年の締切前に」 / Headline 「私の利益、税金いくら?」 / 「約20.3万円」 (count-up 約10.2万円 → 約20.3万円, 0.3s ease-out) / subline 「利益100万円・課税口座の例」
- Frame 2: 課税口座なら20万3,150円、NISAなら0円 / Frame 3: 口座と年末の締切日を確認
- Music: bgm-10 Vibe Tracks - Beat Your Competition
- Python:
  g=1_000_000; 所得税 g*0.15=150,000; 復興特別所得税 150,000*0.021=3,150; 住民税 g*0.05=50,000; 計 203,150 (= g*0.20315)

## Facts used (sources)
- 上場株式等の譲渡益: 所得税15%・住民税5%、ほかに所得税額×2.1%の復興特別所得税 → 20.315%: 国税庁 暮らしの税情報(令和8年度版) https://www.nta.go.jp/publication/pamph/koho/kurashi/html/04_5.htm ; タックスアンサーNo.1463 (令和8年4月1日現在) https://www.nta.go.jp/taxes/shiraberu/taxanswer/shotoku/1463.htm
- NISA: 年間 つみたて120万円・成長240万円、非課税保有限度額1,800万円(成長1,200万円)、簿価残高方式で枠の再利用可、非課税保有期間無期限: 金融庁 https://www.fsa.go.jp/policy/nisa2/about/nisa2024/summary.pdf
- NISA口座の損失は「ないものとみなされ」る(損益通算不可): 国税庁 暮らしの税情報
- 年末締切: LIMO https://finance.yahoo.co.jp/news/detail/e2dbd86712ae2715d9307a8679a45b894017c2be (2026-11-17, 証券会社ごとに確認が必要)
- 令和9年度税制改正大綱 決定 2026-12-18: https://www.jimin.jp/news/policy/214884.html

## Unconfirmed (do not use without checking)
- 大綱のNISA項目(つみたて投資枠へのETF追加要件、成長投資枠から暗号資産ETF除外、こどもNISA払出し): 一次資料 https://storage.jimin.jp/pdf/news/policy/214884_1.pdf で要確認
- 2026年の各証券会社の投信・米国株の年末締切日

## Material for tomorrow's carousel
- Cover: 「私の利益、税金いくら?」or「NISAで税金いくら違う?」 + 「約20.3万円」 / 「利益100万円・課税口座の例」
- Slide 2: 課税口座なら20万3,150円、NISA口座なら0円
- Calculation basis: 100万円×15%=15万円 / 15万円×2.1%=3,150円 / 100万円×5%=5万円 / 計20万3,150円 (python検算済み)
- Table (≤4×3): 利益 | 課税口座の税金 | NISA → 10万円 20,315円 0円 / 50万円 101,575円 0円 / 100万円 203,150円 0円 (要python再検算)
- Conditions/exceptions: NISAの損失は損益通算できない / 年間360万円・総額1,800万円の上限 / 売った枠は翌年以降に簿価分が復活 / 特定口座(源泉徴収あり)は自動で天引き / 配当は受取方法(株式数比例配分方式)でNISAでも課税になる場合あり(要確認)
- Checklist: 口座の種類を確認 / 今年の枠の残り / 年末の締切日 / 損益通算の可否 / 配当の受取方法
