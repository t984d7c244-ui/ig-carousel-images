# 2026-12-20 (Sun) EN Reel notes — @moose.43361742

## Topic
Housing money: the 30-year fixed mortgage rate fell to 7.15% this week (Freddie Mac PMMS, Dec. 17, 2026), but it is still well above a year ago (6.21%). On a $400,000 30-year fixed loan, principal and interest is about $249 a month more than a year ago.

## Why it's current
- Freddie Mac PMMS released Thu. Dec. 17, 2026: 30-yr 7.15% (prior week 7.23%, year ago 6.21%); 15-yr 6.55% (prior week 6.51%, year ago 5.47%). "Lowest level in over a month" (Sam Khater, Freddie Mac chief economist, GlobeNewswire release).
- Next PMMS: Thursday (check holiday schedule).

## Hook (count-up + zoom first frame)
- Kicker "NEW THIS WEEK"; headline "Mortgage rates just fell. Still:"; key number "+$249" (count-up $0 -> +$249); subline "A month vs. a year ago"
- Frame 2: "7.15% now. 6.21% a year ago." On a $400,000 loan, that's $249 more every month. (30-year fixed, P&I only)
- Frame 3: What it means for your wallet: run your own number (loan size, rate quote, 30 years), then add taxes, insurance and PMI. National averages; rate depends on credit, down payment, area.
- Music: bgm-07.mp3, Silent Partner - Summer Smile

## Facts and sources
- Freddie Mac PMMS (Dec. 17, 2026): https://www.freddiemac.com/pmms ; release: https://www.globenewswire.com/news-release/2026/12/17/3423926/0/en/mortgage-rates-fall-to-7-15.html . PMMS = conventional, conforming, fully amortizing purchase loans, 20% down, excellent credit.
- NAR existing-home sales, released Dec. 9, 2026 (November data): 3.49M SAAR, -6.2% m/m, -14.7% y/y, lowest since July 2010; median price $409,400 (-0.1% y/y); first-time buyers 31%; all-cash 30%; months' supply 5.2; Housing Affordability Index 104.3 (109.1 a year earlier; avg 126.2 since 1981). Regional medians: Northeast $521,000, Midwest $318,200, South $355,400, West $607,600. https://www.nar.realtor/newsroom/existing-home-sales-decreased-6-2-percent-in-november (older than 7 days by Dec. 21: context only; check whether December data released Dec. 2026/Jan. 2027 is out)
- Week-over-week: on $400,000, 7.15% vs 7.23% = about $22/month less (The Company Chronicle calc, verified: $21.65).

## Material for tomorrow's carousel (2026-12-21, Monday: full housing math)
- Second-slide hook idea: "Rates dropped this week. Your payment is still $249 a month higher than last year's buyer." (yellow: $249)
- Formula: M = L × i / (1 − (1 + i)^−n), i = annual rate / 12, n = 360. Verified with python:
  - $400,000: 7.15% -> $2,702/mo; 6.21% -> $2,452/mo; gap $249/mo, about $2,990/yr
  - Total interest over 30 years on $400,000: 7.15% -> $572,586; 6.21% -> $482,890 (about $89,700 more)
  - Median-price example: $409,400 home (NAR Nov.), 20% down = $81,880, loan $327,520 -> $2,212/mo P&I at 7.15%
- Table (loan | 7.15% now | 6.21% a year ago): $300,000 | $2,026 | $1,839 ; $400,000 | $2,702 | $2,452 ; $500,000 | $3,377 | $3,066 (gaps $187 / $249 / $311)
- Conditions: P&I only; add property taxes, homeowners insurance, HOA, PMI if under 20% down (verify a current PMI range from an official/reputable source before using); your quote depends on credit, down payment, points, loan type, area; national figures vary by area; no rate predictions, no buy/wait advice.
- Checklist: know your target loan size; get a rate quote with APR; add taxes + insurance + PMI; compare total interest; check first-time buyer programs (HUD/state housing finance agency).
- Re-check the next Freddie Mac PMMS (Thu.) before use and say what changed.
