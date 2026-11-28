# Evidence-backed systematic strategies for a US retail investor ($10k taxable, long-only), as of 2026-11-28

Research-method note for the report writer: this session could run web searches but could NOT open pages directly (morningstar.com, slickcharts.com, cboe.com, allocatesmartly.com, substack hosts were all blocked by the session network policy). Every figure below therefore comes from a search-result excerpt, not from a full read of the primary document. Figures are labelled **[BT]** = backtest/in-sample, **[LIVE]** = live fund or post-publication, **[2nd]** = secondary/blog source of lower reliability. Anything I know from background but could not source in this session is listed under Gaps as "unverified recall", never under Cited Findings.

## 1. Buy-and-hold baselines and forward expected returns

### Takeaway
The S&P 500 returned about +17.9% in 2025 (third straight double-digit year) and is up roughly 7-12% price YTD in 2026 depending on the date in November; T-bills pay about 4.2% risk-free. Every major valuation-based forecaster expects US large-cap equities to return far less over the next 7-10 years than the trailing decade (roughly 4-6% nominal from Vanguard/PGIM/Morningstar; negative real from GMO), which raises the relative appeal of cash and lowers the hurdle a tactical strategy must clear, but does not by itself make timing profitable.

### Cited Findings
- S&P 500 total return 2025: 17.9% (RBC); YCharts shows 17.88% for 2025 and 25.02% for 2024. Price-only about 16% — [RBC Wealth Management](https://www.rbcwealthmanagement.com/en-us/insights/us-equity-returns-in-2025-record-breaking-resilience?refid=refid); [YCharts](https://ycharts.com/indicators/sp_500_total_return_annual); [Seeking Alpha: third year in a row of double-digit returns](https://seekingalpha.com/article/4831067-third-year-in-row-double-digit-sp500-returns)
- S&P 500 2026 YTD as of the 2026-10-30 close: total return 11.77%, price return 10.73% — [Slickcharts](https://www.slickcharts.com/sp500/returns/ytd)
- Week of 2026-11-13: index up 10.46% YTD (Advisor Perspectives) / 10.25% (LPL weekly table) — [Advisor Perspectives](https://www.advisorperspectives.com/dshort/updates/2026/11/13/s-p-500-snapshot-stocks-up-2-5-to-log-best-week-since-august); [LPL](https://www.lpl.com/research/blog/weekly-market-performance-november-13-2026.html)
- Around 2026-11-18 the index closed at 7323.63, reported as +6.98% YTD (Dow Jones data); it had closed at 7666.45 around 2026-10-01 — [Morningstar/Dow Jones Nov 2026](https://www.morningstar.com/news/dow-jones/202611188038/sp-500-falls-023-to-732363-data-talk); [Morningstar/Dow Jones Oct 2026](https://www.morningstar.com/news/dow-jones/202610018747/sp-500-rises-019-to-766645-data-talk)
- Historical S&P 500 drawdowns: 2007-2009 price decline 56.8% over 517 calendar days (Oct 9 2007 - Mar 9 2009); about -49% to -51% on total-return/monthly bases; 2020 about -34% on daily closes; 2022 -25.3% (price index) — [DQYDJ drawdown history](https://dqydj.com/sp-500-drawdown-history/); [Hartford Funds](https://hartfordfunds.com/practice-management/client-conversations/managing-volatility/how-quickly-do-stocks-begin-to-bounce-back.html); [MSCI](https://www.msci.com/research-and-insights/blog-post/a-historical-look-at-market-downturns-to-inform-scenario-analysis)
- A 60/40 (S&P 500 / Bloomberg US Agg) portfolio fell about 31% in 2007-2009 versus about 51% for the S&P 500 — [MSCI](https://www.msci.com/research-and-insights/blog-post/a-historical-look-at-market-downturns-to-inform-scenario-analysis)
- Average calendar-year maximum intra-year drawdown for US stocks is about 15% — [Advisor Perspectives, Mar 2026](https://www.advisorperspectives.com/commentaries/2026/03/21/ups-downs-stock-market-volatility)
- Mid-2022 snapshot (May 2022): standard 60/40 -12%, 100% US stocks -17% YTD — [Bogleheads thread via Reddit mirror](https://lr.in.psf.lt/r/Bogleheads/comments/upbzkg/hedgefundies_excellent_adventure_update_this)
- Cash: 3-month Treasury constant-maturity yield 4.21% on 2026-11-02; about 4.2% for the week of 2026-11-06 — [FRED DGS3MO](https://fred.stlouisfed.org/series/dgs3mo); [MarketXLS](https://marketxls.com/indicators/treasury_rate_3m_weekly)
- Fed funds target 3.75%-4.00%, held on 2026-10-28 by a 10-2 vote with two dissenters favouring a hike; next meeting Dec 8-9 2026 — [Federal Reserve minutes 2026-10-28](https://federalreserve.gov/monetarypolicy/fomcminutes20261028.htm); [Admiral Markets recap](https://admiralmarkets.com/analytics/traders-blog/warsh-press-conference-october-2026)
- Vanguard (Dec 2025 outlook for 2026): US equities 4.0%-5.0% annualized over 10 years, US bonds 3.8%-4.8%, ex-US equities 4.9%-6.9%; preference order favours high-quality US bonds, then US value equities; the muted US forecast is attributed almost entirely to large-cap technology valuations — [Vanguard press release, Dec 10 2025](https://corporate.vanguard.com/content/corporatesite/us/en/corp/who-we-are/pressroom/press-release-vanguard-releases-2026-economic-and-market-outlook-121025.html); [Vanguard VEMO 2026 PDF](https://corporate.vanguard.com/content/dam/corp/research/pdf/isg_vemo_2026.pdf)
- Vanguard VCMM run as of 2025-12-31: US equities about 3.9%-5.9% over 10 years; later monthly updates show 3.8%-5.8% and 3.3%-5.3% (dates of those two not confirmed; a June 30 2026 forecast page exists) — [Vanguard return forecasts](https://corporate.vanguard.com/content/corporatesite/us/en/corp/vemo/vemo-return-forecasts.html); [Vanguard forecasts as of June 30 2026](https://corporate.vanguard.com/etc.clientlibs/corporatesite/clientlibs/clientlib-site/resources/dwcharts/xEN0i-3.htm)
- GMO 7-year forecast, 2026-09-30 edition: US Large about -7.3% real per year (mean reversion to "normal" rates) / about -5.1% (low-rate scenario); January 2026 edition about -6.5% / -4.9%; June 2026 about -8.1% / -6.7%. CAUTION: chart text extracted poorly, numbers need checking against the PDF — [GMO 7-Year Asset Class Forecast Sep 2026 PDF](https://www.gmo.com/globalassets/articles/gmo-7-year-asset-class-forecast/2026/gmo-7-year-asset-class-forecastsep26.pdf); [Advisor Perspectives 3Q 2026](https://www.advisorperspectives.com/commentaries/2026/10/22/gmo-7-year-forecast-3q-2026)
- AQR 2026 Capital Market Assumptions (published 2026-01-14, data as of 2025-12-31): expected real return of a global 60/40 is 3.4%, about 1.5 points above the 2021 all-time low but well below the nearly 5% long-run US average since 1900 — [AQR](https://www.aqr.com/insights/research/alternative-thinking/2026-capital-market-assumptions-for-major-asset-classes)
- Morningstar's roundup (Christine Benz, Jan 2026): Morningstar's own multi-asset team projects 5.3% nominal for US stocks and 4.5% for US aggregate bonds over 10 years; BlackRock about 4.9% for aggregate bonds over five years; JPMorgan 6.1% for investment-grade bonds — [Morningstar 2026 edition](https://www.morningstar.com/markets/experts-forecast-stock-bond-returns-2026-edition)
- Trimmed average across eight firms in that roundup: real returns of about 2.6% US stocks, 4.5% developed ex-US, 4.3% emerging markets, 2.2% US bonds — [Wealthtender analysis](https://wealthtender.com/insights/analysis-of-2026-expert-market-predictions/)
- PGIM 10-year: US large-cap 6.0% (down 0.5) in one edition, 5.2% (from 5.3%) in another; global 60/40 about 6.2% at about 10% volatility. Editions dated 2025-12-31 and 2026-09-30 are not reconciled — [PGIM 2026 CMA](https://www.pgim.com/us/en/individual/insights/market-portfolio/outlooks/2026-capital-market-assumptions)

### Inferences
- The 7323.63 close implies a 2025 year-end level near 6845, and a fall of about 3% between Nov 13 and Nov 18 2026 and about 4.5% from the early-October level. A precise YTD figure for Nov 27-28 2026 was not obtained; use "roughly +7% to +11% price YTD, a few points more with dividends".
- With T-bills at about 4.2% and consensus US equity forecasts at about 4-6% nominal, the forecast equity risk premium over cash is about 0-2 points per year (negative on GMO's numbers). That is the strongest quantitative argument for any strategy that sometimes holds cash, and equally for simply holding a lower-equity static mix.
- Valuation forecasts have been pessimistic on US equities for most of the last decade while the S&P 500 compounded at about 14%/yr (see section 4), so they are weak timing tools.

### Gaps
- No sourced figures obtained for VTI, VT (global equity) or a 60/40 fund for 2025, 2026 YTD, or the full-year 2022 60/40 loss. Unverified recall: a US 60/40 lost roughly 16-17% in 2022; VT returned more than the S&P 500 in 2025 because ex-US stocks outperformed.
- Long-run (since 1926) S&P 500 CAGR and volatility not sourced this session. Unverified recall: about 10% nominal CAGR and about 15-20% annualized volatility; Sharpe about 0.4.
- Research Affiliates and BlackRock US-equity 10-year numbers not retrieved. AQR's US-equity-specific figure not retrieved; a Bloomberg-syndicated piece citing "US stocks 3.6% real, global 60/40 1.9%" is dated ambiguously and conflicts with the 3.4% 60/40 figure — [The Wealth Advisor](https://www.thewealthadvisor.com/article/aqr-cuts-6040-forecast-again-and-warns-unpalatable-choices) — do not use without checking.
- The Morningstar roundup excerpt lists Vanguard at 6.7% nominal for US large caps over 10-15 years, which conflicts with Vanguard's own 4.0-5.0% range; unresolved (may be a different horizon/segment or an extraction error).

## 2. Trend following and tactical asset allocation (Faber, GEM, Keller VAA/DAA/BAA, ADM, managed futures)

### Takeaway
Backtests of every TAA model show equity-like returns with roughly half the volatility and drawdown, but post-publication results are clearly weaker: returns regress toward (or below) a 60/40 while the drawdown-reduction benefit mostly persists. The only period since 2020 in which trend clearly beat buy-and-hold was 2022; it lagged badly in the V-shaped 2020 and 2023-2025 markets, and the SG Trend Index had its worst 12 months on record to April 2025.

### Cited Findings
- **Faber 10-month SMA rule**: hold each asset when its month-end price is above its 10-month simple moving average, otherwise hold cash; checked monthly — [Faber, SSRN paper](https://mebfaber.com/wp-content/uploads/2016/05/SSRN-id962461.pdf)
- Faber **[BT]** 1973-2012, five asset classes, gross: timing 10.5%/yr vs buy-and-hold 9.9%/yr; annual standard deviation 7.0% vs 10.3%. The 13-asset variant reached 12.0% at 7.1% standard deviation with a worst calendar-year loss of -10.7% (2013 update) — [CXO Advisory summary](https://www.cxoadvisory.com/technical-trading/long-term-outperformance-from-trends-defined-by-moving-averages/); [Faber 2013 update](https://gallery.mailchimp.com/6750faf5c6091bc898da154ff/files/Faber_Quant_2013_Update.pdf)
- Faber GTAA **[LIVE-style re-test]**: a 20-year out-of-sample re-run of the 2007 model found returns below the in-sample period — [Concretum Group](https://concretumgroup.substack.com/p/global-tactical-asset-allocation)
- Applied to a 2x S&P 500 position, a moving-average rule beat buy-and-hold on absolute return in only 49% of rolling 3-year periods while generating positive alpha in 69% of them **[2nd]** — [The 7 Circles summary of Gayed/Bilello](https://the7circles.uk/?p=36245)
- **Antonacci GEM rule**: monthly, compare 12-month returns of US equities, ex-US equities and T-bills; hold the stronger equity index if it beats T-bills, otherwise hold aggregate bonds. GEM **[BT]** 1974-2013: about 17.4% CAGR, Sharpe about 0.9; max drawdown reported as about -22% by one source and about -10% by another (conflict unresolved) **[2nd]** — [dualmomentumsystems.com](https://dualmomentumsystems.com/strategies/global-equities-momentum); [reblnc.com](https://reblnc.com/insights/dual-momentum)
- GEM later windows **[BT incl. post-publication years] [2nd]**: Jan 2000 - Sep 2026 CAGR 8.6%, max drawdown -21.9%; 1980 - Sep 2026 CAGR 13.8% net of trading costs; one tracker shows a 10-year (2016-2026) CAGR of 12.3% with -17.8% max drawdown, another shows -33.7% max drawdown on a different window — [strategyindex.io](https://strategyindex.io/gem.html); [bestfolio GEM](https://bestfolio.app/strategies/gem); [backtestedstrategies.com](https://www.backtestedstrategies.com/strategies/dual-momentum-backtest/)
- ReSolve's robustness study of GEM (1950-2018): attractive risk-adjusted results in- and out-of-sample (1950-1973 and 2012-2018), but the original specification's out-of-sample result regressed to the median of alternative parameter choices, i.e. the published parameters were somewhat lucky — [Advisor Perspectives, "GEM: A Craftsman's Perspective", May 2019](https://api.advisorperspectives.com/articles/2019/05/06/global-equity-momentum-a-craftsmans-perspective)
- Antonacci attributes GEM's lower return versus pure relative momentum to occasional whipsaws and lags at turning points — [Antonacci extended backtest post, Oct 2018](https://www.hvst.com/posts/extended-backtest-of-global-equities-momentum-X34TPYzQ)
- **Keller models [BT] [2nd]**: VAA 15.9% CAGR, -20.9% max drawdown; DAA 12.3% CAGR, Sharpe 0.97, -19.5% max drawdown — [bestfolio strategies](https://bestfolio.app/strategies)
- Independent check: DAA beats VAA on CAGR in three of four universes but has worse max drawdown in all four, contradicting the authors' paper — [CXO Advisory](https://www.cxoadvisory.com/strategic-allocation/multi-class-momentum-portfolio-with-canary-crash-protection/); [Keller & Keuning DAA paper](https://www.researchgate.net/publication/326859452_Breadth_Momentum_and_the_Canary_Universe_Defensive_Asset_Allocation_DAA)
- Calendar 2022 **[post-publication, 2nd]**: DAA-G12 -10.11%, VAA-G4 -11.24%, Accelerating Dual Momentum -24.11%, BAA-G4 aggressive +2.78% (BAA was published in 2022, so that is partly in-sample) — [bestfolio, "Dual Momentum's 2022 Problem"](https://bestfolio.app/blog/dual-momentum-2022-canary-models)
- Allocate Smartly (tracks 100+ published TAA models): Keller's strategies "remain among the top performers we track in real-time out-of-sample trading" (page roughly 4 years old); TAA "did reasonably well in 2025 and has done very well in these early days of 2026" relative to 60/40 — [Allocate Smartly, Bold Asset Allocation](https://allocatesmartly.com/bold-asset-allocation/); [Allocate Smartly, outperformance attribution](https://allocatesmartly.com/why-taa-is-performing-well-now-outperformance-attribution/)
- Allocate Smartly's earlier position: against a risk-matched benchmark TAA "has largely done what it's designed to do", and 60/40's post-GFC outperformance benefits from hindsight — [Alpha Architect guest post, Apr 2017](https://alphaarchitect.com/tactical-asset-allocation-us-6040-benchmark/)
- **Time-series momentum (Moskowitz, Ooi, Pedersen 2012)**: 12-month trend signal across 58 futures, 1985-2009; diversified portfolio Sharpe above 1.0 gross, about 2.5x the equity market's, low correlation to passive benchmarks. This is long/short futures, not replicable long-only with ETFs — [paper PDF](https://w4.stern.nyu.edu/facdir/lpederse/papers/TimeSeriesMomentum.pdf); [Quantpedia](https://quantpedia.com/strategies/time-series-momentum-effect)
- **Managed-futures live record [LIVE]**: SG Trend Index calendar returns +27.35% (2022), -4.17% (2023), +2.66% (2024), +2.39% (2025) — [Systematic Review, "DBMF Deconstructed"](https://systematicreview.substack.com/p/dbmf-deconstructed-what-the-marketing)
- SG Trend fell 18.7% in the 12 months to 2025-04-30, the worst 12-month result in the index's 25-year history (per Virtus AlphaSimplex) — [AdvisorAnalyst](https://advisoranalyst.com/?p=167192)
- DBMF **[LIVE]** calendar returns: +21.53% (2022), -8.94% (2023), +7.25% (2024), +13.84% (2025); other sources put 2022 at 18.7%-21.6% — [Yahoo Finance DBMF performance](https://finance.yahoo.com/quote/DBMF/performance/)
- KMLM **[LIVE]** calendar returns: +30.37% (2022; other sources 24%-31%), -5.66% (2023), -1.70% (2024), -3.02% (2025) — [Yahoo Finance KMLM performance](https://finance.yahoo.com/quote/KMLM/performance/)
- 2026 YTD through April 8: KMLM about +7%, DBMF about +8%, while equities were selling off **[2nd]** — [24/7 Wall St, Apr 10 2026](https://247wallst.com/investing/2026/04/10/the-3-managed-futures-etfs-that-made-money-while-the-sp-500-crashed/)
- Timing luck: four otherwise identical tactical strategies rebalanced in different weeks of the month ended at $4,139 versus $6,797 per $1 over the long backtest; Hoffstein calls this an uncompensated risk — [Newfound, rebalance timing luck](https://blog.thinknewfound.com/tag/rebalance-timing-luck/); [BSIC summary](https://bsic.it/lucky-numbers-the-overlooked-role-of-rebalance-timing-luck/)

### Inferences
- SG Trend compounded to roughly +28% cumulative over 2022-2025 with all of it earned in 2022; over 2023-2025 it was about flat (+0.7% cumulative) while the S&P 500 returned roughly +26%, +25% and +18%. Trend's value in that window was diversification, not return.
- A long-only monthly SMA or dual-momentum rule on equities would have been in equities for most of 2023-2025 and so roughly matched the market less whipsaw costs (2020 COVID, 2022-2023 turns, the April 2025 tariff drop). No sourced live figure quantifies this for Faber or GEM; treat "post-2014 underperformance versus the S&P 500 by several points per year" as likely but unverified.
- Monthly-signal TAA has moderate-to-high turnover (a full position switch is a 100% turnover event), and each exit from a winning equity position in under 12 months realises short-term gains — see section 7.
- Published single-parameter models (10-month, 12-month lookback) carry specification and timing luck; the GEM robustness result and the Newfound timing-luck work both imply a realistic expectation at the median of nearby parameter choices, not the published headline.

### Gaps
- Allocate Smartly's member-area live-versus-backtest statistics per strategy could not be opened (host blocked). No year-by-year GEM, Faber GTAA, VAA, DAA or ADM live returns for 2020 and 2023-2026 were obtained.
- GMOM (Cambria Global Momentum ETF) performance since inception versus the S&P 500 was not found. Unverified recall: it has trailed the S&P 500 by a wide margin since its 2014 launch.
- Not sourced this session (unverified recall): Hurst, Ooi, Pedersen "A Century of Evidence on Trend-Following Investing" (positive net returns every decade since 1880); AQR "You Can't Always Trend When You Want" (2010s weakness attributed to smaller market moves, not crowding).
- 2026 full-year YTD for SG Trend, DBMF, KMLM beyond April not obtained.

## 3. Volatility targeting / volatility-managed portfolios

### Takeaway
The headline Moreira-Muir alpha exists in-sample but does not survive as an implementable real-time strategy: out of sample, and after costs, volatility-managed versions do not reliably beat the unmanaged portfolio. Volatility scaling is defensible as risk control, not as a return source.

### Cited Findings
- Cederburg, O'Doherty, Wang, Yan (JFE 2020), 103 equity strategies: volatility-managed versions outperform in 53 cases and underperform in 50 in direct comparisons; the Moreira-Muir spanning-regression alphas are confirmed but require ex-post optimal weights, and feasible real-time versions "typically underperform" the unscaled originals because of structural instability — [paper PDF](https://www.lehigh.edu/~xuy219/research/COWY.pdf); [Alpha Architect summary](https://alphaarchitect.com/does-portfolio-timing-based-on-volatility-signals-outperform-buy-and-hold/)
- Barroso and Detzel (2021): after transaction costs none of the volatility-managed portfolios generate positive alpha (as cited in the same literature) — [Alpha Architect summary](https://alphaarchitect.com/does-portfolio-timing-based-on-volatility-signals-outperform-buy-and-hold/)
- Wang and Yan (2021): managing on downside volatility does better, positive alphas for 89 of 94 anomalies **[BT]** — [paper PDF](https://www.lehigh.edu/~xuy219/research/Downside.pdf)
- Bitcoin evidence: a plain volatility rule with no trend signal captured most of the drawdown improvement attributed to a 200-day trend filter (2017-2025) **[2nd]** — [summitward.com](https://summitward.com/learn/crypto-trend-following)

### Inferences
- A long-only $10k account cannot lever up in calm periods without margin or leveraged ETFs, so "volatility targeting" reduces to de-risking in volatile periods, which gives lower drawdown and lower return, plus taxable sales.

### Gaps
- Harvey et al. (2018) "The Impact of Volatility Targeting" not retrieved. Unverified recall: volatility scaling improves Sharpe mainly for equities and credit ("risk assets") because of the leverage effect, has little effect for bonds/commodities/FX, and reliably reduces tail risk and volatility-of-volatility.
- Original Moreira-Muir (2017) statistics not retrieved.

## 4. Factor tilts via cheap ETFs (momentum, quality, value, low-vol, small value)

### Takeaway
Over the last 10 years live, momentum (MTUM) and value (VLUE) ETFs roughly matched or beat the S&P 500 depending on end date, quality (QUAL) roughly matched it, and minimum volatility (USMV) lagged by about 3-4 points a year. Academic premia have roughly halved after publication. Factor ETFs are the most tax-efficient "systematic" option because the turnover happens inside the ETF wrapper.

### Cited Findings
- 10-year annualized total returns as of 2026-06-23 **[LIVE]**: MTUM about 18.0%, VLUE about 16.0%, QUAL about 14.6%, USMV about 9.8%, S&P 500 about 13.9% — [PortfoliosLab multi-factor portfolio](https://portfolioslab.com/portfolio/multi-factor-portfolio)
- Conflicting 10-year figures (different as-of dates): MTUM 16.23%, QUAL 14.67%, USMV 10.46% (StockAnalysis); MTUM 14.36% vs S&P 500 about 13% (Koalagains, undated) — [StockAnalysis](https://stockanalysis.com/etf/compare/rsp-vs-iwm-vs-vtv-vs-schd-vs-mtum-vs-usmv-vs-vug-vs-qual/); [Koalagains](https://koalagains.com/etfs/BATS/MTUM/performance-returns)
- Momentum had a very strong first half of 2026, reported about 15-20 points ahead of the plain S&P 500 YTD by mid-June 2026 **[2nd]** — [24/7 Wall St, June 17 2026](https://247wallst.com/investing/2026/06/17/forget-the-plain-sp-500-the-momentum-version-captured-the-run-and-beat-it-by-15-this-year/)
- McLean and Pontiff (Journal of Finance 2016), 97 anomalies: long-short returns are 26% lower out-of-sample and 58% lower post-publication; decay is larger for anomalies concentrated in large, liquid, low-idiosyncratic-risk stocks — [paper PDF](https://www.hec.ca/finance/Fichier/McLean.pdf)
- Jacobs and Mueller (JFE 2020): the US is the only one of 39 markets with a reliable post-publication decline — [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0304405X19301618)
- Vanguard's 2026 outlook ranks US value equities second-best on risk-return behind high-quality US bonds and above US growth — [Vanguard press release](https://corporate.vanguard.com/content/corporatesite/us/en/corp/who-we-are/pressroom/press-release-vanguard-releases-2026-economic-and-market-outlook-121025.html)

### Inferences
- Live 10-year factor-ETF excess returns versus the S&P 500 range from about -4 points (USMV) to about +2-4 points (MTUM, end-date sensitive). MTUM's lead depends heavily on 2024-H1 2026; at other end dates in 2022-2023 it trailed. A single-factor tilt therefore has roughly coin-flip odds of beating the index over 5-10 years, with a small positive expected edge at best.
- A factor ETF held for years defers capital gains exactly like an index fund, unlike any strategy in sections 2, 5, 6.

### Gaps
- AVUV (launched Sept 2019) versus SPY since inception not sourced; one secondary source claims about +3.1%/yr versus IWM, which is a different benchmark — [brimindinvest.com](https://www.brimindinvest.com/blog/factor-investing-guide-2026). Unverified recall: AVUV beat SPY in 2021-2022, lagged in 2023-2025.
- Volatility, max drawdown and Sharpe per factor ETF not obtained. Long-run Fama-French premia figures not sourced this session.

## 5. Leveraged ETF strategies (200-day SMA rotation; HFEA UPRO/TMF)

### Takeaway
The 200-day rule improves the risk-adjusted profile of leveraged equity in backtests but still carries 50-80% drawdowns; HFEA lost about 57% in calendar 2022 with a 64% peak-to-trough fall and took until mid-2024 to recover. With $10k these are lottery-like bets with meaningful risk of a loss the investor will not sit through.

### Cited Findings
- "Leverage for the Long Run" rule (Gayed and Bilello, 2016): hold leveraged S&P 500 when the index closes above its 200-day SMA, otherwise T-bills. **[BT]** 1928-2015, 2x version: gross Sharpe 0.51 vs 0.30 for unlevered buy-and-hold; max drawdown -78% for the 2x rotation vs -86% for buy-and-hold and -99% for constant 2x leverage. Assumes 1%/yr leverage cost and zero switching costs; the 1928 start just before the Depression flatters SMA rules — [CXO Advisory](https://www.cxoadvisory.com/volatility-effects/leveraging-the-u-s-stock-market-based-on-sma-rules/)
- TQQQ with a 200-day rule **[BT/part live, 2nd]**: worst drawdown trimmed from -82% (buy-and-hold) to -61%; another table shows 30.5% CAGR / -48.1% drawdown for the rule vs 40.1% / -81.7% for holding TQQQ over 2010-2026 (column labels uncertain) — [drradiancetrades Substack](https://drradiancetrades.substack.com/p/buy-and-hold-tqqq-backtest); [GitHub backtest PR](https://github.com/susiyuan5/suinvestment/pull/273)
- Parameter fragility **[2nd]**: over 2017-2026 one 200-day TQQQ setup showed 45.1% CAGR with a -60.9% drawdown, but only 4 of 9 settings beat plain QQQ's Sharpe, the rule earned only about 0-2%/yr over 2017-2022, and a band variant had a -95.8% drawdown — [FinLab](https://finlab.finance/en/blog/leveraged-etf-timing-backtest)
- SSO (2x) rotation over a five-year test: Sharpe 0.555 vs 0.524 for SPY, a negligible edge — [QuantConnect](https://www.quantconnect.com/research/15351/leveraged-etfs-with-systematic-risk-management/)
- HFEA (55% UPRO / 45% TMF) **[LIVE]**: calendar 2022 about -57.5%; drawdown -64.2% from 2021-12-28 to 2022-10-12, not recovered until 2024-07-02 (631 days from trough); a -67.4% drawdown is also listed for Feb-Mar 2020 — [PortfoliosLab HFEA](https://portfolioslab.com/portfolio/p83itkc7j0rh96rrnlgld037)
- Mid-2022: HFEA -42% YTD in May 2022 versus -12% for 60/40; later cited at -53% YTD while the S&P 500 was -16%; cause was simultaneous stock and long-bond losses under rising rates — [Bogleheads thread mirror](https://lr.in.psf.lt/r/Bogleheads/comments/upbzkg/hedgefundies_excellent_adventure_update_this); [ETF Central](https://www.etfcentral.com/news/hedgefundies-excellent-adventure-3x-leveraged-etf-portfolio)

### Inferences
- The 200-day rule cannot protect against gap/crash risk inside a single day or a fast drop from near highs (1987-style, Feb-Mar 2020, April 2025): a 3x fund can lose 30-60% before a daily-close signal is acted on. Risk of permanent impairment is the dominant failure mode, followed by repeated whipsaw losses amplified 2-3x, and volatility decay in sideways markets.
- Every exit is a taxable event, typically short-term; the strategy is the least tax-efficient of the low-frequency options.

### Gaps
- No sourced post-2016 live track record for the exact Gayed 200-day rule with UPRO/SSO; TQQQ's own 2022 peak-to-trough figure (unverified recall: about -79% to -82%) not confirmed beyond the "-82%" buy-and-hold figure above.

## 6. Short-term and "automatable" retail strategies (mean reversion, overnight, PEAD, ORB, crypto trend, option selling, 0DTE)

### Takeaway
There is no credible evidence that any of these earns a net-of-cost, after-tax edge for a retail account at $10k. The best-documented ones are either decayed (PEAD in liquid stocks), a trade of return for lower volatility (BXM/PUT, crypto trend), or documented net losers for retail in aggregate (0DTE, day trading).

### Cited Findings
- **Covered calls / cash-secured puts**: Cboe factsheet data from 1986 on monthly data: BXM 8.6%/yr vs S&P 500 11.2%/yr; worst drawdown -35.8% vs -50.9% — [Cboe BXM factsheet](https://cdn.cboe.com/resources/indices/factsheet/CboeGlobalIndices_BXM-Index.pdf) as quoted in [tradermarkus.com](https://tradermarkus.com/covered-call/)
- BXM 10-year annualized return reported as 8.0% (Cboe factsheet), 6.2% (WisdomTree, Oct 2025) and 7.3% vs 14.8% for the S&P 500 (S&P DJI table) — different as-of dates; all show roughly half the index's return over the last decade — [WisdomTree](https://www.wisdomtree.com/investments/blog/2025/10/02/why-fear-pays-the-case-for-put-writing-over-call-writing); [S&P DJI research](https://www.spglobal.com/spdji/en/documents/research/research-defining-paths-with-options-based-index-strategies.pdf)
- BXM beat the S&P 500 in only 5 of 23 calendar years 2003-2025 (2007, 2008, 2011, 2015, 2022) **[2nd]** — [tradermarkus.com](https://tradermarkus.com/covered-call/)
- PUT index, July 1986 - Aug 2023: 9.40%/yr vs 9.91% for the S&P 500, with standard deviation 10.26% vs 15.38% — [Cboe](https://www.cboe.com/insights/posts/white-paper-shows-volatility-risk-premium-facilitated-higher-risk-adjusted-returns-for-put-index)
- ProShares (a seller of competing products): over the last ten years BXM delivered about one-third of the S&P 500's cumulative return — [ProShares](https://www.proshares.com/browse-all-insights/insights/covered-call-strategies-balancing-yield-and-total-return)
- **0DTE**: retail traders in S&P 500 0DTE options lost more than $70 million over a bit more than two years, more than $50 million of it transaction costs; average daily retail losses rose from $184,000 to $358,000 after daily expirations began in May 2022 (Beckmeyer, Branger, Gayda, Univ. of Muenster, 2023) — [Bloomberg, Apr 21 2023](https://www.bloomberg.com/news/articles/2023-04-21/day-traders-lose-358-000-per-day-gambling-on-zero-day-options)
- Retail option trades overall lost more than $4 billion after costs from Nov 2019 to June 2021 (consistent with Bryzgalova, Pavlova, Sikorskaya 2022) — [WealthManagement.com](https://www.wealthmanagement.com/equities/retail-investors-are-in-love-with-same-day-options)
- **Day trading**: Taiwan (Barber, Lee, Liu, Odean): fewer than 1% of day traders (about 4,000 of 450,000 a year) earn reliable net profits. Brazil (Chague, De-Losso, Giovannetti; 19,646 new futures day traders, 2013-2015): of those persisting 300+ sessions, 97% lost money and 1.1% earned more than minimum wage **[2nd summaries]** — [currentmarketvaluation.com](https://www.currentmarketvaluation.com/posts/the-data-on-day-trading.php); [enlightenedstocktrading.com](https://enlightenedstocktrading.com/what-percentage-of-traders-lose-money/)
- **PEAD**: Martineau (Critical Finance Review 2022): drift began disappearing from non-microcap stocks in 2001 and was gone by 2006. Two 2025 papers dispute this (one reports a t-statistic of 2.18 across all stocks, i.e. marginal and dependent on microcaps/design choices) — [Martineau paper](https://cfr.ivo-welch.info/published/papers/martineau2021rest.pdf); [UCLA Anderson Review](https://anderson-review.ucla.edu/is-post-earnings-announcement-drift-a-thing-again/)
- **Crypto trend [BT, 2nd]**: a 200-day rule on bitcoin gave slightly higher CAGR than holding and cut the worst drawdown from about -77% to about -64% (2018-2026) — [boringedge.com](https://boringedge.com/bitcoin-200-day-moving-average-strategy-backtest/)
- Out-of-sample decay: a train/test study found the moving-average rule's Sharpe edge over buy-and-hold fell from +0.38 (train) to +0.05 (test), concluding "no reliable edge"; a 50/200 backtest showed Sharpe 1.07 vs 1.04 with lower return; a 2025 walk-forward of 456 variants reported a deflated Sharpe of 0.00 — [GitHub btc-ma-backtest](https://github.com/whoistorres/btc-ma-backtest); [finzdata](https://data.finzdata.com/s/bitcoin-50-200-moving-average-trend-2a424b); [GitHub btc-predictor issue](https://github.com/cuauhtemocbe/btc-predictor/issues/181)

### Inferences
- Option-writing indices earn roughly equity-like Sharpe with about two-thirds of the volatility over 1986-2023 but have given up about half the index's return in the 2015-2025 bull market; in a taxable account premiums are short-term income and assignment forces realisation. On $10k, one S&P 500 ETF option contract controls roughly $65k-$75k of stock, so a cash-secured "wheel" is only possible on low-priced single stocks, which adds concentrated single-name risk the index data do not reflect.
- Crypto trend rules mainly swap a 75% drawdown for a 60% one. Bitcoin's history is one asset over about 15 years with a handful of cycles, so any backtest has very few independent observations.
- Strategies with daily turnover (RSI-2, overnight, ORB) generate hundreds of short-term taxable lots and wash-sale complications; a pre-tax edge of a few basis points per trade is unlikely to survive spreads plus ordinary-income tax.

### Gaps
- No sources retrieved this session for: RSI-2 / Connors mean reversion decay; the overnight-versus-intraday anomaly net of costs (Lou, Polk, Skouras); opening-range breakout (Zarattini et al.); cross-sectional crypto momentum papers; AQR/Israelov covered-call research; JEPI/XYLD live results. Unverified recall: the overnight effect is real gross but is roughly consumed by twice-daily spread costs; published ORB results depend on leverage, a small universe of "stocks in play" and a short sample; RSI-2 on index ETFs weakened markedly after about 2010-2012.
- Cboe index pages could not be opened to confirm factsheet dates; BXM 10-year figures conflict (6.2%-8.0%).

## 7. Transaction-cost and tax drag in a taxable account

### Takeaway
For a taxable account, tax is the largest and most certain cost of any tactical strategy: sourced estimates put the drag at roughly 1-2 percentage points a year versus buy-and-hold deferral, which is about the size of (or larger than) the pre-tax edge that tactical models have delivered out of sample.

### Cited Findings
- Research Affiliates, "Tactical and Tax Aware GTAA": the alpha from tactical allocation "can be easily exceeded by the increased taxes that result from profitable turnover" — [Research Affiliates PDF](https://www.researchaffiliates.com/content/dam/ra/publications/pdf/713-tactical-and-tax-aware-gtaa.pdf)
- Trend-following backtest at 35% short-term / 20% long-term rates **[BT, 2nd]**: after-tax CAGR falls to 7.1%-8.0% for three trend variants versus 8.9% for buy-and-hold liquidated at the end; in a tax-deferred account the same strategies are close to buy-and-hold — [Algorithmic Fire](https://algorithmicfire.com/post/capital-gains-tax-impacts-on-trend-following-strategies)
- Morningstar finding cited by Fidelity: investors who ignore taxes lag by about 2% a year on average — [Fidelity](https://www.fidelity.com/bin-public/060_www_fidelity_com/documents/landing-zones/tax-sensitive-investment-management.pdf)
- Bernstein illustration: a high-turnover portfolio realising half short-term and half long-term gains nets 3.6% after tax versus 4.8% when turnover is held to 30% and all gains are long-term — [Bernstein, "Taxes: What a Drag"](https://www.bernstein.com/content/dam/bernstein/us/en/pdf/whitepaper/TaxesWhatADrag.pdf)
- 2026 preprint on dynamic stock/bond/gold portfolios: tax drag grows with turnover; even a zero-turnover benchmark loses about 1.6 points at the top bracket, mostly at terminal liquidation — [arXiv 2609.07946](https://arxiv.org/pdf/2609.07946)
- Newfound: trend equity produces a lumpy tax profile, large long-term gains in some years interspersed with years of no gains or short-term losses — [Newfound, taxes tag](https://blog.thinknewfound.com/tag/taxes/)
- Costs ignored in headline backtests: Gayed/Bilello assume no switching costs; MOP time-series momentum Sharpe ratios are gross — [CXO Advisory](https://www.cxoadvisory.com/volatility-effects/leveraging-the-u-s-stock-market-based-on-sma-rules/); [MOP paper](https://w4.stern.nyu.edu/facdir/lpederse/papers/TimeSeriesMomentum.pdf)

### Inferences
- The drag scales with the investor's bracket. Short-term gains are taxed as ordinary income and long-term gains at preferential rates (0% for lower incomes), so a low-bracket investor loses less in absolute points, but the buy-and-hold alternative may then be taxed at 0%, keeping the relative gap.
- Trend strategies do have one tax-friendly property: they tend to hold winners (often past 12 months in long bull runs) and cut losers quickly, producing short-term losses. This partly offsets the drag but does not remove it, because every exit after a long run realises the entire deferred gain.
- At $10k with commission-free ETF trades, explicit costs are negligible for monthly strategies; taxes, bid-ask spreads on less liquid ETFs or crypto, and leveraged-ETF expense ratios (about 0.9%) dominate.
- Managed-futures ETFs (DBMF, KMLM) distribute their gains as taxable income annually; they are structurally tax-inefficient in a taxable account.

### Gaps
- No peer-reviewed, strategy-specific after-tax study of Faber/GEM/Keller models was retrieved; the 1-2 point figure is triangulated from one blog backtest, two wealth-manager white papers and a preprint.
- Robinhood-specific crypto spread costs and state taxes were out of scope/not researched.

## 8. What credible researchers conclude: odds of beating buy-and-hold

### Takeaway
The consistent conclusion is that trend/tactical overlays are a risk-management tool, not a return enhancer: over 5-10 years they have roughly even or worse odds of beating buy-and-hold on total return (worse after tax), but a good chance of delivering lower drawdown and similar-or-better Sharpe. The option with the best risk-adjusted odds for $10k taxable is a low-turnover core (index, possibly with a diversified factor tilt and a deliberate cash/T-bill share), with trend used only if the investor values drawdown control more than expected return.

### Cited Findings
- Moving-average timing beat buy-and-hold on absolute return in only 49% of rolling 3-year periods while showing positive alpha (risk-adjusted) in 69% **[2nd]** — [The 7 Circles](https://the7circles.uk/?p=36245)
- Allocate Smartly: versus an appropriately risk-matched benchmark TAA "has largely done what it's designed to do"; underperformance versus the S&P 500 or a US 60/40 after 2009 reflects benchmark choice — [Alpha Architect guest post](https://alphaarchitect.com/tactical-asset-allocation-us-6040-benchmark/)
- Alpha Architect horse race (2015): a robust, diversified trend+momentum allocation matches or beats Dual Momentum with stronger drawdown protection; the claim is about drawdown control, not beating equities — [Alpha Architect](https://alphaarchitect.com/asset-allocation-horserace-robust-asset-allocation-raa-vs-dual-momentum/)
- Newfound (Hoffstein): trend following is not market timing in the forecasting sense; it buys and sells after tops and bottoms have formed, produces many small losses and occasional large payoffs, and fails in sudden one-off drops such as 1987 — [Hoffstein, "Is trend following market timing?"](https://www.linkedin.com/pulse/trend-following-market-timing-corey-hoffstein); [Acquirers Podcast, "No pain, no premium"](https://acquirersmultiple.com/2019/03/the-acquirers-podcast-episode-3-corey-hoffstein-of-newfound-research-no-pain-no-premium/)
- Newfound: diversify across what, how and when (assets, signal definitions, rebalance dates) because single-specification results are dominated by luck — [Newfound, Apr 2018](https://blog.thinknewfound.com/2018/04/diversifying-the-what-how-and-when-of-trend-following/)
- ReSolve on GEM: published specification regressed to the median of alternatives out of sample — [Advisor Perspectives](https://api.advisorperspectives.com/articles/2019/05/06/global-equity-momentum-a-craftsmans-perspective)
- DBi's Andrew Beer (Morningstar interview): 2025 was "very difficult" for many managed-futures funds, yet the diversification case stands — [Morningstar](https://www.morningstar.com/markets/why-managed-futures-funds-are-here-stay-says-dbis-andrew-beer)
- Research Affiliates: tactical alpha is easily exceeded by taxes on profitable turnover — [Research Affiliates PDF](https://www.researchaffiliates.com/content/dam/ra/publications/pdf/713-tactical-and-tax-aware-gtaa.pdf)

### Inferences
Comparison table (figures from the sections above; "n/s" = not sourced this session).

| Strategy | Rule | Backtest (period) | Live / post-publication | Turnover / tax | Main failure mode |
|---|---|---|---|---|---|
| Buy-and-hold S&P 500 | Hold | about 11.2%/yr 1986-on (Cboe factsheet comparison); drawdowns -51% to -57% (2007-09), -34% (2020), -25% (2022) | +25.0% 2024, +17.9% 2025, about +7-11% price 2026 YTD | Near zero; gains deferred | Deep drawdown; low forward return forecasts (Vanguard 4-5%) |
| T-bills | Hold | n/s | about 4.2% yield, Nov 2026 | Interest taxed annually | Rate cuts; inflation |
| Faber 10-mo SMA (multi-asset) | Above 10-mo SMA else cash, monthly | 10.5%/yr, 7.0% vol vs 9.9%/10.3% buy-and-hold, 1973-2012 gross | Weaker than in-sample (Concretum 20-yr re-test); exact n/s | Moderate; short-term gains on exits | Whipsaw in V-shaped markets |
| GEM dual momentum | 12-mo relative + absolute, monthly | about 17.4% CAGR, Sharpe about 0.9, 1974-2013 | 8.6% CAGR 2000-Sep 2026; 12.3% over 2016-2026 (trackers, not fund data) | 1-2 switches/yr; all-in/all-out realisations | Single-parameter luck; 2022 (ADM -24%); late re-entry |
| Keller VAA/DAA | Canary-asset breadth momentum, monthly | VAA 15.9% / -20.9% DD; DAA 12.3% / -19.5% DD | 2022: about -10% to -11%; "among top performers" per Allocate Smartly (dated) | High; frequent full switches | Overfitting risk; high turnover; cash drag |
| Managed futures ETFs | Multi-asset long/short trend | MOP gross Sharpe above 1, 1985-2009 | SG Trend +27.4%, -4.2%, +2.7%, +2.4% (2022-25); DBMF +21.5%, -8.9%, +7.3%, +13.8% | Internal; taxable distributions | Long flat periods; -18.7% in 12m to Apr 2025 |
| Vol-managed equity | Scale exposure by inverse recent variance | Positive in-sample alpha | 53 of 103 beat unmanaged; none after costs | High | No real-time edge; cannot lever up long-only |
| Factor ETFs | Hold MTUM/QUAL/VLUE/USMV | Premia about 58% lower post-publication | 10-yr to Jun 2026: MTUM about 18%, VLUE about 16%, QUAL about 14.6%, USMV about 9.8% vs S&P about 13.9% | Low at investor level | Multi-year factor droughts; end-date sensitivity |
| 2x/3x + 200-day SMA | Levered above 200-day, T-bills below | Sharpe 0.51 vs 0.30, max DD -78% (2x), 1928-2015 | TQQQ rule: -48% to -61% DD; about 0-2%/yr 2017-2022 in one test | High; short-term gains | Gap risk, whipsaw x3, ruin |
| HFEA | 55% UPRO / 45% TMF | n/s | 2022 -57.5%; -64% DD; recovered Jul 2024 | Quarterly rebalance | Stocks and bonds falling together |
| Covered call / put-write | Sell 1-month ATM options on S&P 500 | BXM 8.6% vs 11.2%; PUT 9.40% vs 9.91% at 10.3% vs 15.4% vol | BXM 10-yr about 6-8% vs about 14-15% S&P | Premiums taxed short-term | Capped upside in bull markets |
| 0DTE / day trading | Intraday | none credible | Retail aggregate net losers; fewer than 1% reliably profitable | Extreme | Costs exceed edge |
| Bitcoin trend | 200-day or 50/200 MA | DD -64% vs -77%; similar CAGR | Sharpe edge +0.38 in-sample to +0.05 out-of-sample | Moderate | Tiny sample; 60%+ drawdowns remain |

- Probability framing (inference, not a sourced statistic): on total return over 5-10 years, a long-only trend overlay on equities has under-50% odds pre-tax of beating buy-and-hold in a taxable account and clearly lower odds after the 1-2 point tax drag; on max drawdown it has high odds of doing better in a slow bear market (2000-02, 2008, 2022) and no advantage in fast crashes (1987, 2020, April 2025).
- If one strategy must be chosen on risk-adjusted odds, the evidence here ranks (a) low-cost buy-and-hold of a global or US index with a deliberate T-bill allocation sized to the investor's drawdown tolerance, optionally (b) a diversified factor tilt, ahead of (c) a simple, slow, diversified trend rule, which is preferable only when drawdown limitation is the explicit objective or the money sits in a tax-advantaged account. Leveraged, option-selling, intraday and crypto-timing strategies rank below these on the evidence.
- The low forward equity-return forecasts and the 4.2% T-bill yield narrow the opportunity cost of holding some cash; a static allocation captures that without requiring a timing model to be right.

### Gaps
- No Elm Wealth / Victor Haghani material and no AQR trend-specific commentary (for example on the 2010s) was retrieved; no source gave an explicit numeric "probability of beating buy-and-hold over 5-10 years" other than the 49%/69% rolling-3-year statistic, which is from a secondary summary of a leveraged-rotation paper. Unverified recall: Elm Wealth applies a modest trend overlay explicitly as risk management and argues sizing matters more than signal.
- Allocate Smartly's aggregate live-versus-backtest statistics, which would be the single best data source for this question, could not be accessed.
- To close the main gaps the following hosts need to be allowed in the session network settings: www.morningstar.com, www.slickcharts.com, www.cboe.com, allocatesmartly.com, concretumgroup.substack.com.
