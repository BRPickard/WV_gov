# Robinhood platform constraints for bot / AI-agent trading in a $10k US retail account (as of 2026-11-28)

**Verification caveat that applies to the whole file.** In this research session, direct page fetches to robinhood.com, finra.org and techcrunch.com were blocked by the sandbox network (DNS failure). Every finding below therefore rests on web-search result extracts of the cited pages, not on a full read of the page. Where the cited URL is a primary source (Robinhood support/newsroom, FINRA notice), the wording was seen only as a search extract; where the URL is a third-party blog, it is labelled as such. Anything a decision depends on (fees, approval defaults, account type of the Agentic account) should be re-read at the primary URL before building.

---

## 1. Does Robinhood offer an official trading API? (crypto API, equities, 2025-2026 announcements, MCP / agentic features)

### Takeaway
Yes, as of 2026 there are two official programmatic routes: the Robinhood Crypto Trading API (since May 2024, crypto only) and, new since May 27, 2026, "Agentic Trading" — official Robinhood Trading and Banking MCP servers that let an external AI agent (or a built-in "Robinhood Agent") place equity, single-leg option and crypto orders in a separate, dedicated "Agentic account". There is still no general-purpose public REST API for stocks/ETFs/options aimed at conventional third-party bots; the MCP route is the only sanctioned way to automate equities.

### Cited Findings
- Robinhood launched Agentic Trading in beta on May 27, 2026; customers can connect agents using Robinhood's Trading and Banking MCP servers, with API documentation and integration guides on its support site (search extract of primary). — [Robinhood newsroom: "Robinhood is Now Open to Agents"](https://robinhood.com/newsroom/robinhood-is-now-open-to-agents/); [TechCrunch, 2026-05-27](https://techcrunch.com/2026/05/27/robinhood-now-lets-your-ai-agents-trade-stocks/)
- At launch the feature only allowed stock trading; later sources describe tool groups covering account/portfolio, watchlists, market data, equities, options and crypto. Coverage of the expansion is inconsistent across third-party sources. — [TechCrunch](https://techcrunch.com/2026/05/27/robinhood-now-lets-your-ai-agents-trade-stocks/); [Finder review (third party)](https://www.finder.com/stock-trading/robinhood-agentic-accounts)
- Trading MCP endpoint is `https://agent.robinhood.com/mcp/trading`; documented setup for Codex CLI is `codex mcp add robinhood-trading --url https://agent.robinhood.com/mcp/trading`, and guides also cover Claude Code. — [GitHub k-rudee/robinhood-ai-agent docs (unofficial write-up)](https://github.com/k-rudee/robinhood-ai-agent/blob/main/docs/mcp-trading.md); [Robinhood support: "Onboarding an external agent"](https://robinhood.com/us/en/support/articles/agentic-trading-overview/)
- "Your agent can only place trades in your Robinhood Agentic account" and cannot trade in other Robinhood accounts; however the agent reportedly receives read access to all the customer's Robinhood accounts (account numbers, balances, positions, transactions, watchlists, scans). — [Robinhood support: Onboarding an external agent](https://robinhood.com/us/en/support/articles/agentic-trading-overview/); [Finder (third party)](https://www.finder.com/stock-trading/robinhood-agentic-accounts)
- Eligibility: requires an existing primary Robinhood individual investing account in good standing; the Agentic account counts toward a cap of ten individual investing accounts. During MCP authentication Robinhood prompts the user to open the dedicated Agentic account. — [Robinhood support: Onboarding an external agent](https://robinhood.com/us/en/support/articles/agentic-trading-overview/); [Robinhood support: Setting up an agent](https://robinhood.com/us/en/support/articles/setting-up-an-agent/)
- Scope limits: agents can place long equity, option and crypto orders; "Multi-leg options: Not available. Place multi-leg orders yourself in the app." Crypto: "Your agent can trade crypto but can't transfer, stake, or lend it"; requires a linked Robinhood Crypto account and updated agreements; agent crypto trading is unavailable in some states including New York. — [Robinhood support: Trading with your agent](https://robinhood.com/us/en/support/articles/trading-with-your-agent/); [Crypto Times, 2026-08-18 (crypto rollout for agentic accounts)](https://www.cryptotimes.io/2026/08/18/robinhood-rolls-out-agentic-accounts-for-crypto-trading/)
- Two agent types exist: built-in "Robinhood Agents" (in-app custom agents; one built-in agent per Robinhood account per one source) and external agents connected over MCP. Trade approvals are ON by default for built-in agents (agent proposes, user manually places) and OFF by default for MCP/external accounts; "Certain trades may still require your approval even when trade approvals are turned off"; in California and Connecticut approvals must stay on for crypto trades. Approvals for MCP accounts were described as still rolling out. — [Robinhood support: Robinhood Agents overview](https://robinhood.com/us/en/support/articles/robinhood-agents-overview/); [Robinhood support: Trading with your agent](https://robinhood.com/us/en/support/articles/trading-with-your-agent/)
- No separate fee for MCP access; standard Robinhood brokerage fees apply (third-party listing, not Robinhood). — [Gamut MCP listing (third party)](https://www.gamut.so/mcp/payments-finance/robinhood)
- One third-party source states Robinhood has never offered a public stock API for third-party bots and that its terms limit API and MCP use to the customer's own personal use. — [jorgai.com (third party)](https://jorgai.com/blog/can-you-automate-trading-on-robinhood)
- Robinhood Crypto Trading API was announced May 30, 2024. — [Robinhood newsroom](https://robinhood.com/us/en/newsroom/robinhood-crypto-trading-api/)
- Crypto API has v1 ("Place crypto orders without fee tiers") and v2 ("Place crypto orders with fee tiers") order endpoints; only v2 orders count toward 30-day volume for fee tiers; a US support page says v2 orders are charged the standard rate until reduced/standard tiers are fully rolled out. — [Robinhood support: Crypto Trading API](https://robinhood.com/us/en/support/articles/crypto-api); [Robinhood support: Crypto fee tiers](https://robinhood.com/us/en/support/articles/crypto-fee-tiers)
- HOOD Summit 2025 (Sept 10, 2025): Robinhood announced Cortex-powered custom indicators and custom scans on Robinhood Legend (describe logic in natural language rather than code), slated for all Gold customers "early next year" (2026); also Robinhood Social. — [Robinhood newsroom: HOOD Summit 2025](https://robinhood.com/newsroom/hood-summit-2025-news); [Robinhood support: HOOD Summit 2025 product announcements](https://robinhood.com/us/en/support/articles/hood-summit-product-announcements)
- Robinhood's disclosure for custom indicators/scans says outputs are not research and do not provide the information needed to make an investment decision. — [Robinhood custom indicators and scans disclosure (PDF)](https://cdn.robinhood.com/assets/robinhood/legal/custom_indicators_and_scans_disclosure.pdf)
- HOOD Summit 2026 ("Engines of Creation", recap dated Oct 7, 2026) brought "15+ new products", including "Agent Apps" with skills (Nasdaq Investor Intelligence named as one of the first skills). — [Robinhood newsroom recap, 2026-10-07](https://robinhood.com/newsroom/a-look-backon-hood-summit-engines-of-creation/); [Robinhood support: HOOD Summit 2026 product announcements](https://robinhood.com/us/en/support/articles/hood-summit-2026-product-announcements/)

### Inferences
- For a $10k account the legitimate automation path is: keep the main account, open the Agentic account, fund it with whatever portion the bot may risk, and connect an MCP-capable client. A conventional cron-style Python bot is only "official" if it speaks MCP to `agent.robinhood.com` (or uses the Crypto API for crypto); there is no documented REST key for equities.
- Because approvals are OFF by default for external MCP agents, an external agent can trade autonomously unless the user turns approvals on; the blast radius is bounded by the Agentic account balance, not by per-order caps (no published dollar/order limits were found).
- Read access to all accounts means a compromised or prompt-injected agent can exfiltrate full financial data even though it can only trade the Agentic sleeve.
- Cortex custom indicators/scans are analysis tooling inside Legend, not an execution API.

### Gaps
- Could not read Robinhood's primary pages directly. Unverified: whether the Agentic account is cash or margin, whether fractional shares / dollar-based orders / extended-hours or 24-hour sessions / short selling / recurring investments are available to agents, MCP rate limits, authentication/token lifetime, whether unattended (headless, scheduled) operation is permitted or needs periodic re-authentication, and which AI clients are officially listed.
- The exact date options were added to agentic trading, and whether the feature is still labelled "beta" in November 2026, were not confirmed.
- Details of HOOD Summit 2026's 15+ products (and whether any equities REST API was announced) could not be retrieved; no source found claimed a public equities REST API.
- Robinhood Strategies (robo-advisor) fees and terms: no source retrieved in this session.
- docs.robinhood.com was not fetched; current Crypto API auth scheme and rate limits unverified.

---

## 2. Status and risk of unofficial libraries (robin_stocks, pyrh); what the agreements say about automated access

### Takeaway
Unofficial libraries drive Robinhood's private mobile/web endpoints with the user's own credentials; they have repeatedly broken on login as Robinhood moved to device approvals / "verify it's you" flows, and nothing in Robinhood's terms authorises them. Now that an official agent channel exists, using a reverse-engineered client for equities is hard to justify.

### Cited Findings
- robin_stocks GitHub issues report login failing instead of prompting for MFA, `KeyError: 'detail'` in the login function, community patches to `authentication.py` (handling the "sheriff" verification workflow) that worked and then broke again, and the device-approval login type remaining unresolved for some users. Threads were undated in the search extract. — [robin_stocks issue #524 (mirror)](https://github.qingwei-s.workers.dev/jmfernandes/robin_stocks/issues/524); [robin_stocks issue #511 (mirror)](https://github.fontlos.workers.dev/jmfernandes/robin_stocks/issues/511)
- Robinhood's device-approval login sends a notification to a trusted Robinhood device; untrusted devices must "Verify it's you" another way. — [Robinhood support: Device approvals](https://robinhood.com/us/en/support/articles/device-approvals); [Robinhood support: Verify it's you](https://robinhood.com/us/en/support/articles/verify-its-you/)
- A Robinhood customer agreement says Robinhood "may, in Robinhood's sole discretion, provide third parties with an application programming interface", that API Products may use security controls differing from Robinhood's, and that the end-user agreement with an API Licensee is between the customer and the licensee only. — [Robinhood Customer Agreement (PDF copy; version/date not confirmed current)](https://assets.ctfassets.net/5ft2qdzfrz9o/mH0SAQ6JgyXbSATJJUQti/92bfb7e78bff1de690cf57cbd629f126/Customer_Agreement.pdf)
- Explicit anti-automation wording was found in Robinhood's self-custody wallet agreement (not the brokerage agreement): it prohibits using "any robot, spider, crawler, scraper, script, browser extension, offline reader, or other automated means or interface not authorized by us to access the services". — [Robinhood Self-Custody Wallet Licensing and User Agreement (PDF)](https://cdn.robinhood.com/assets/self_custody/self-custody-wallet-agreement.pdf)
- Robinhood's SEC filings note third parties may misappropriate data "through website scraping, robots, or other means" and that it may use technological or legal measures to stop them. — [Robinhood Form 10-K FY2023](https://www.sec.gov/Archives/edgar/data/1783879/000178387924000054/hood-20231231.htm)

### Inferences
- Unofficial libraries are a maintenance and availability risk first (auth flow changes break them without notice) and a contractual risk second (unauthorised automated interface). A bot that cannot log in cannot close positions.
- The existence of the MCP channel weakens any argument that private-endpoint automation is tolerated.

### Gaps
- No primary-source clause in the current US brokerage Customer Agreement explicitly banning bots/scraping was located; the current agreement text was not read. Treat "prohibited" as likely but unverified for the brokerage agreement.
- No reliable, documented cases of accounts being restricted specifically for robin_stocks/pyrh use were found; anecdotes exist but none from a citable source in this session.
- Current maintenance status of robin_stocks and pyrh in late 2026 not verified.

---

## 3. Credential sharing and liability for authorised vs. unauthorised activity

### Takeaway
Robinhood places responsibility for anything an authorised third party or agent does on the customer; it expressly disclaims supervising agents. Giving a bot or third-party service your login is treated as authorised access.

### Cited Findings
- "You are ultimately responsible for the trades your AI agent places in your Agentic account." — [Robinhood support: Trading with your agent](https://robinhood.com/us/en/support/articles/trading-with-your-agent/)
- The setup page makes the customer responsible for the agent's actions and says Robinhood does not control, supervise, monitor, recommend, or audit agents. — [Robinhood support: Setting up an agent](https://robinhood.com/us/en/support/articles/setting-up-an-agent/)
- Customer agreement language: if the customer authorises or allows third parties to gain access to Robinhood's services, the customer bears resulting losses; use of third-party API products is at the customer's own risk. — [Robinhood Customer Agreement (PDF copy; currency unconfirmed)](https://assets.ctfassets.net/5ft2qdzfrz9o/mH0SAQ6JgyXbSATJJUQti/92bfb7e78bff1de690cf57cbd629f126/Customer_Agreement.pdf)
- Third-party analysis of agent-error liability concludes losses from an agent's mistakes generally fall on the customer. — [Finder: AI trading agent liability (third party)](https://www.finder.com/investments/ai-trading-agent-liability)

### Inferences
- An agent's bad trade is an authorised trade. Fraud-reimbursement style protections for unauthorised activity should not be assumed to cover an agent the user connected, nor a session opened by sharing credentials with a script.

### Gaps
- Robinhood's account-protection / unauthorised-activity reimbursement commitment text and its exclusions for shared credentials were not retrieved.
- SIPC treatment of the Agentic account not checked (presumably the same as any brokerage account, unverified).

---

## 4. Pattern Day Trader rule status and what applies to a $10k account in November 2026

### Takeaway
The PDT rule is gone. The SEC approved FINRA's Rule 4210 amendments on April 14, 2026, effective June 4, 2026: the pattern-day-trader designation, the $25,000 minimum equity and day-trade counting were replaced by intraday margin standards. Robinhood states that from June 4, 2026 its margin accounts have no day-trade restrictions or day-trade calls. Cash accounts are unchanged: unlimited day trades with settled funds, T+1 settlement, good-faith-violation rules still apply.

### Cited Findings
- FINRA Regulatory Notice 26-10 (issued April 20, 2026) announces the amendments replacing the day-trading margin provisions in their entirety with intraday margin standards; effective date June 4, 2026; firms needing more time may phase in until October 20, 2027. — [FINRA Regulatory Notice 26-10 (PDF)](https://www.finra.org/sites/default/files/2026-04/Regulatory-Notice-26-10.pdf)
- SEC approval dated April 14, 2026 (reported as accelerated approval, Release No. 34-105226 per secondary source). — [ThinkAdvisor, 2026-04-14](https://www.thinkadvisor.com/amp/2026/04/14/sec-approves-plan-removing-day-trading-limit-for-small-investors/); [fennedge.ai (secondary, release number)](https://fennedge.ai/learn/articles/pdt-rule-replaced-intraday-margin-2026)
- Robinhood: on June 4, 2026 FINRA's intraday margin standards replace PDT; from that date there are "no more day trade restrictions or day trade calls" in a Robinhood margin account, and prior PDT flags/restrictions are removed automatically. — [Robinhood support: Day trading](https://robinhood.com/us/en/support/articles/day-trading/); [Yahoo Finance on Robinhood's announcement](https://finance.yahoo.com/markets/options/articles/robinhood-announces-major-changes-fourth-150000434.html)
- The replacement framework is risk-based intraday margin with no equity minimum for day trading; investor.gov notes a transition period. — [Investor.gov glossary: pattern day trader](https://www.investor.gov/introduction-investing/investing-basics/glossary/pattern-day-trader); [E*TRADE: PDT rule change](https://us.etrade.com/knowledge/library/margin/pattern-day-trading-rule-change)
- T+1: sales settle one trading day after trade date since May 28, 2024; Robinhood cash accounts cannot trade with unsettled funds. — [Robinhood support: T+1 settlements](https://robinhood.com/us/en/support/articles/T1-settlements); [Robinhood support: Settlement and buying power](https://robinhood.com/support/articles/settlement-and-buying-power/)
- A good faith violation is buying with unsettled proceeds and selling the new position before those proceeds settle; it occurs only in cash accounts and repeated violations can lead to restriction. — [M1 help: good faith violation (third party)](https://help.m1.com/en/articles/9331978-what-is-a-good-faith-violation)

### Inferences
- A $10k Robinhood margin account can now day trade without the old 3-in-5 limit, subject to intraday margin (the account must be able to margin its intraday exposure) and to Robinhood's house rules. A bot should still size to real-time buying power and handle margin-deficiency rejections.
- In a cash account the bot's turnover is capped by settlement: roughly, each dollar can be round-tripped once per trading day.
- Because firms may phase in through Oct 20, 2027, behaviour differs by broker; Robinhood appears to have implemented on day one, but alternatives (Section 6) may not have.
- One July 2026 third-party guide still described PDT as applying to margin accounts — it conflicts with Robinhood's own page and FINRA 26-10 and should be treated as stale.

### Gaps
- The text of Notice 26-10 and the SEC order were not read; the precise intraday margin mechanics for a sub-$25k Reg T account (how deficiencies are computed/cured, treatment of options) are unverified here.
- Whether the Agentic account itself can be margin-enabled is unknown.
- Robinhood's specific GFV thresholds and penalties (commonly a 90-day restriction after repeated violations at many brokers) were not confirmed from a Robinhood source.
- Regulation T's separate $2,000 minimum for margin borrowing was not re-verified.

---

## 5. Costs at Robinhood

### Takeaway
Explicit costs for US stocks/ETFs are near zero (no commission; small sell-side regulatory pass-throughs); the real costs are implicit: PFOF-routed execution, crypto fees/spread, margin interest, and tax. Several fee figures conflict across third-party sources and must be checked against Robinhood's fee schedule.

### Cited Findings
- Regulatory pass-throughs on sells: SEC fee quoted at $20.60 per $1,000,000 of sale principal; FINRA TAF $0.000195 per share on equity sells, capped at $9.79 per trade. — [brokerage-review.com Robinhood fees 2026 (third party)](https://www.brokerage-review.com/online-brokers/fees/robinhood.aspx); [beginnerbull.com (third party)](https://beginnerbull.com/robinhood-fees-explained/)
- Margin: lowest tier reported at 5.25% for balances up to $50,000 "as of Sep 17, 2026", stepping down to 4.2% above $50M; other (apparently older) pages cite 6.5-8% or 6.75%. Robinhood Gold ($5/month or $50/year) includes the first $1,000 of margin interest-free. — [brokerage-review.com margin rates (third party)](https://www.brokerage-review.com/online-brokers/marginrates/robinhood.aspx); [Robinhood newsroom HOOD Summit 2025 (Gold price)](https://robinhood.com/newsroom/hood-summit-2025-news)
- Options per-contract fee: sources conflict — one says $0.50 per contract for standard accounts as of mid-2026; another says $0.65 per contract, free with Gold. — [wealthvieu.com (third party)](https://wealthvieu.com/investing/robinhood/fees/); [brokerchooser.com (third party)](https://brokerchooser.com/broker-reviews/robinhood-review/robinhood-fees)
- PFOF: Robinhood Securities' Rule 606/607 disclosure says payment is a fixed percentage of the NBBO spread, cited as 12.35% for regular hours, and acknowledges SEC exam staff's observation of a potential trade-off between payments received and price improvement/execution quality, while asserting PFOF does not interfere with best execution. — [RHS SEC Rule 606 and 607 Disclosure (PDF)](https://cdn.robinhood.com/assets/robinhood/legal/RHS%20SEC%20Rule%20606%20and%20607%20Disclosure.pdf)
- Robinhood's quarterly 606 routing reports for 2026 are published via FINRA. — [RHS 606 report Q2 2026](https://cdn.finra.org/606/2026/165998_606_NMS_2026_Q2_V1.pdf)
- Robinhood publishes execution-quality statistics supplied by S3 Matching Technologies. — [Robinhood: Our execution quality](https://robinhood.com/us/en/about-us/our-execution-quality)
- An SEC comment letter (file 4-887) reports a strongly negative correlation (-0.91) between price improvement and PFOF across brokers. — [SEC comment letter, file 4-887 (PDF)](https://www.sec.gov/comments/4-887/4887-753447-2321514.pdf)
- Amended SEC Rule 605 execution-quality reporting became effective August 1, 2026 per Robinhood's policy blog, which argues 605 reports cannot show whether one broker's order flow is easier to execute (company-authored advocacy). — [Robinhood policy blog, 2026-09-28](https://robinhood.com/us/en/policy/blog/rule-605-and-the-limits-of-efficacy/)
- Crypto: fee-tier schedule quoted at 0.10%-0.85% depending on 30-day volume, but that figure came from the EU page with a promotion through Oct 31, 2025; for the US API, v2 orders are charged the standard rate until tiers fully roll out. — [Robinhood EU support: crypto fee tiers](https://robinhood.com/eu/en/support/articles/crypto-fee-tiers); [Robinhood US support: crypto fee tiers](https://robinhood.com/us/en/support/articles/crypto-fee-tiers)
- Outgoing ACATS: $100 per transfer (full or partial) per the help center; a November 2026 fee-tracking log notes Robinhood's fee-schedule PDF appears to show $0 and resolves the conflict as $100. Fractional shares cannot transfer and are liquidated. — [brokerfineprint.com change log (third party)](https://brokerfineprint.com/changes); [brokerage-review.com (third party)](https://www.brokerage-review.com/online-brokers/fees/robinhood.aspx)

### Inferences
- On $10k with small order sizes, SEC/TAF fees are cents per trade; they are not the constraint. For a high-turnover bot, spread capture/price improvement and (in crypto) the percentage fee dominate: a 0.85% taker-style crypto fee would make frequent round trips uneconomic.
- Gold ($50/yr = 0.5% of $10k) is only worth it if the bot uses margin, options-fee waivers (if that claim is true), or Gold-gated tools.

### Gaps
- Robinhood's own fee schedule and margin-rate page were not read; the margin rate, option contract fee (and whether index options/Gold change it), and the exact US crypto fee/spread model via the API in late 2026 are unverified and third-party sources disagree.
- No source retrieved on 24 Hour Market / extended-hours rules, on fractional-share order constraints (order types, minimums), or on whether recurring investments or fractional orders can be placed by an agent.
- No independent, peer-reviewed 2026 cross-broker execution-quality comparison was retrieved; Dyhrberg and Shkilko (2026) is cited only via Robinhood's blog.
- Claimed exemptions (no SEC fee on sells of $500 or less; no TAF on 50 shares or fewer) come from one older third-party page and are unverified.

---

## 6. Alternatives with official APIs; leaving Robinhood via ACATS

### Takeaway
If a conventional code-driven bot (not an LLM agent over MCP) is wanted, brokers with documented REST/WebSocket APIs are the standard choice: Alpaca (developer-first, free paper trading), Interactive Brokers (broadest), Tradier (options-oriented, sandbox), Schwab Trader API (free with account, awkward token refresh), tastytrade, and Public.com (API plus hosted MCP). ACATS out of Robinhood is routine but reportedly costs $100 and fractional shares get sold.

### Cited Findings
- Alpaca: frequently ranked best starting point for Python developers; free paper trading; free tier uses IEX data, full SIP data about $99/month ("Algo Trader Plus"); options support more limited. — [broker-insight.com (third party)](https://broker-insight.com/blog/best-brokers-for-algorithmic-trading); [BrokerChooser: best algo brokers US 2026](https://brokerchooser.com/best-brokers/best-brokers-for-algo-trading-in-the-united-states)
- Interactive Brokers: consistently ranked most complete API across asset classes/markets; more complex to integrate; fees depend on tier. — [BrokerChooser](https://brokerchooser.com/best-brokers/best-brokers-for-algo-trading-in-the-united-states); [quantgenie.ai (third party)](https://quantgenie.ai/blog/best-brokers-for-algorithmic-trading)
- Tradier: recommended for options algos; $0 stock trades and $0.35/contract on the lower tier, $10/month Pro tier; sandbox available. — [jorgai.com broker comparison (third party)](https://jorgai.com/blog/best-brokers-automated-trading-2026)
- Schwab Trader API: free with an account; refresh token expires after seven days (manual re-auth); paper trading (thinkorswim paperMoney) is separate from the API; options $0.65/contract. — [tradealgo.com (third party)](https://www.tradealgo.com/trading-guides/tools/best-broker-apis-for-algorithmic-trading-in-2026)
- Public.com: individual Trading API plus a hosted MCP server at `mcp.public.com/mcp` (also self-hostable via the `publicdotcom-mcp-server` package); included with a brokerage account at no extra cost; API-key auth with per-key trading permissions; no WebSocket/webhook for orders/fills (polling), limit 10 requests/second per account. — [Public.com hosted MCP docs](https://public.com/api/docs/templates/hosted-mcp); [Public.com API FAQ](https://public.com/api/docs/faq); [PyPI: publicdotcom-mcp-server](https://pypi.org/project/publicdotcom-mcp-server/)
- Schwab and JPMorgan Chase are reported to be blocking unauthorised outside AI agents from taking financial actions; Schwab's own assistant cannot execute trades. — [Forkast](https://forkast.news/schwab-and-jpmorgan-block-unauthorized-ai-agents-from-moving-money-as-private-ordering-reaches-financial-core/)
- ACATS out of Robinhood: $100 for full or partial transfers; fractional shares do not transfer in kind. — [brokerfineprint.com (third party)](https://brokerfineprint.com/changes)

### Inferences
- Robinhood is now a credible venue specifically for LLM-agent trading with a ring-fenced account; it is still a poor fit for a deterministic bot needing streaming data, backtest/paper parity and a stable order API. No Robinhood paper-trading environment for agents was found.
- A $100 exit fee is 1% of a $10k account; many receiving brokers reimburse transfer fees, but that was not verified.

### Gaps
- No primary-source verification of any alternative broker's fees, minimums, fractional-share API support, or PDT phase-in status; tastytrade API details not retrieved at all; Alpaca fractional/commission details and IBKR Lite vs Pro API restrictions not retrieved.
- ACATS timing (typically about a week) and reimbursement offers not sourced.

---

## 7. US tax implications for an actively traded taxable account

### Takeaway
A high-turnover bot generates almost entirely short-term gains taxed at ordinary rates (10%-37% federal for 2026), versus 0/15/20% for positions held over a year. Wash-sale rules apply to stocks, ETFs and options (and to crypto ETFs), but as of the latest sources found had not been enacted for directly held crypto, though a House bill would extend them.

### Cited Findings
- 2026 long-term capital gains thresholds: 0% up to $49,450 (single) / $98,900 (MFJ); 15% up to $545,500 (single) / $613,700 (MFJ); 20% above. — [Experian](https://www.experian.com/blogs/ask-experian/long-term-capital-gains-tax-rates/); [Kiplinger](https://www.kiplinger.com/taxes/irs-updates-capital-gains-tax-thresholds)
- Short-term gains are taxed at ordinary income rates: 10%, 12%, 22%, 24%, 32%, 35%, 37% for 2026. — [Bankrate](https://www.bankrate.com/finance/taxes/capital-gains-tax-rates-1.aspx)
- Wash-sale rule (IRC 1091) covers stock and securities; the IRS treats crypto as property, so it does not currently apply to directly held crypto; crypto ETFs and crypto-related stocks are securities and are covered. — [taxstra.com (third party)](https://taxstra.com/crypto-wash-sale-rules/); [collectiveshift.io (third party)](https://collectiveshift.io/us/crypto-wash-sale-rule/)
- Pending legislation: a House Ways and Means bill would apply wash-sale rules to crypto sold after September 14, 2026 if enacted as written; sources conflict on status (advanced by committee in Sept 2026 / awaiting House floor vote); one source confirmed no enactment as of Aug 10, 2026. — [tscpatax.com (third party)](https://tscpatax.com/articles/crypto-wash-sale-2026); [cryptolaw.blog (third party)](https://cryptolaw.blog/crypto-tax-loss-harvesting-2026-irs-rules-wash-sale-risks-and-new-reporting-traps/)
- Form 1099-DA: brokers report gross proceeds for digital-asset sales on or after Jan 1, 2025, and cost basis for assets acquired on or after Jan 1, 2026 and held in the same custodial account; older/transferred lots may lack basis. — [Wikipedia: Form 1099-DA](https://en.wikipedia.org/wiki/Form_1099-DA); [jupid.com (third party)](https://jupid.com/blog/form-1099-da-2026)

### Inferences
- Illustrative drag (arithmetic, not a sourced estimate): a bot earning 10% pre-tax on $10k ($1,000) all short-term nets $780 at a 22% bracket or $760 at 24%, versus $850 if the same gain were long-term at 15% — before state tax. A bot must beat buy-and-hold by that margin plus costs just to tie.
- Bots that re-enter the same ticker within 30 days of a loss will have losses deferred by wash-sale adjustments; near year-end this can produce tax owed on gains while offsetting losses are pushed into the next year. The same ticker traded in the main account and the Agentic account (or an IRA) can wash each other; brokers only track wash sales per account for identical CUSIPs, so the taxpayer must reconcile across accounts.
- If the retroactive-dated crypto wash-sale provision is enacted, crypto loss harvesting after Sept 14, 2026 would be affected — plan as if it may apply.

### Gaps
- No IRS primary source (Pub 550, Topic 409, Form 1099-B instructions) was retrieved in this session; the 3.8% NIIT (thresholds $200k single / $250k MFJ), the $3,000 annual net capital loss deduction limit, and the trader-tax-status / Section 475(f) mark-to-market election are well-established but unsourced here.
- Current status (as of 2026-11-28) of the crypto wash-sale bill is unconfirmed; check Congress.gov.
- No sourced empirical estimate of tax drag for high-turnover retail strategies was found.
- How Robinhood reports Agentic-account activity (separate 1099 or consolidated) is unknown.

---

## 8. Guidance from regulators, brokerages and AI vendors on AI agents executing trades

### Takeaway
Regulators have not banned retail AI-agent trading; FINRA treats agentic AI as a supervisory risk for firms under existing rules, lawmakers are pressing the SEC for a position, and brokerages are split (Robinhood and Public opened official agent channels; Schwab and JPMorgan are blocking unauthorised agents). No AI-vendor policy text was retrieved.

### Cited Findings
- FINRA's 2026 Annual Regulatory Oversight Report (published Dec 9, 2025) added a GenAI section addressing AI agents for the first time, defining them as "systems or programs that are capable of autonomously performing and completing tasks on behalf of a user", and flagging risks: autonomy without human validation, acting beyond intended scope/authority, auditability of multi-step reasoning, sensitive-data disclosure, domain-knowledge gaps, misaligned reward structures. Suggested controls: human-in-the-loop, action tracking, restricted system access. It is examination guidance, not a rule, and does not prohibit agents. — [Sidley summary](https://www.sidley.com/en/insights/newsupdates/2025/12/finra-issues-2026-regulatory-oversight-report); [Debevoise Data Blog](https://www.debevoisedatablog.com/2025/12/11/finras-2026-regulatory-oversight-report-continued-focus-on-generative-ai-and-emerging-agent-based-risks/)
- Democratic members of the House Financial Services Committee wrote to SEC Chair Paul Atkins asking how the SEC will regulate AI agents executing trades on registered brokerage platforms, citing volatility and herding risk. — [WealthManagement.com](https://www.wealthmanagement.com/artificial-intelligence/lawmakers-press-sec-on-ai-trading-agent-oversight)
- Robinhood's model: actions stay inside an authenticated Robinhood environment, the customer approves each agent, and Robinhood disclaims controlling, supervising or auditing connected agents. — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/robinhood-lets-ai-trade-portfolio-190203063.html); [Robinhood support: Setting up an agent](https://robinhood.com/us/en/support/articles/setting-up-an-agent/)
- Schwab and JPMorgan are restricting outside AI agents from financial actions, citing security and unresolved responsibility. — [Forkast](https://forkast.news/schwab-and-jpmorgan-block-unauthorized-ai-agents-from-moving-money-as-private-ordering-reaches-financial-core/)

### Inferences
- The FINRA risk list maps directly onto bot design requirements: hard position/notional limits outside the model, full action logging, least-privilege access (Robinhood's ring-fenced account gives this structurally), and a human approval gate at least initially.
- Browser/computer-use automation of a brokerage website is the weakest path: it is not an authorised interface, is brittle against device approvals, and brokers are actively blocking unauthorised agents. The MCP channel is the sanctioned equivalent.

### Gaps
- No primary text retrieved from Anthropic or OpenAI on agent/computer-use restrictions for financial transactions or trade execution; do not assume either permits or forbids it without checking their current usage policies and product documentation.
- No SEC staff statement, rule proposal or response to the lawmakers' letter was found; date of the letter not captured.
- FINRA's report was seen only through law-firm summaries; any later 2026 FINRA notice specific to retail agentic trading was not found.
