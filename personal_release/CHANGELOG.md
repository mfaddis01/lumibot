# Changelog

## 0.1.0 (2026-12-13)


### Features

* **agent-evals:** add deterministic code-graded evals and structured LumiBot journeys ([af95a71](https://github.com/mfaddis01/lumibot/commit/af95a71104518cc637540e8db3383724e3b5ef2d))
* **agents:** add ChatGPT subscription provider and keep-alive pooling to self.agents.decide() ([2690b55](https://github.com/mfaddis01/lumibot/commit/2690b5591ecd97f7854fe151994747a481876f26))
* **agents:** add generic per-tool circuit breaker for read-only tools ([9ab3194](https://github.com/mfaddis01/lumibot/commit/9ab31944465c76c0b9b49aba1233ca67c2703bc3))
* **agents:** expand built-in ADK progressive-disclosure skills to 11 domains ([92b677d](https://github.com/mfaddis01/lumibot/commit/92b677d1e51d67e71d40d5cb75044c28b4fe3a37))
* **agents:** model family aliases; accept gateway-resolved models ([b3fdd29](https://github.com/mfaddis01/lumibot/commit/b3fdd298b046267aace9a23387c14f7d1a7330e1))
* BotSpot startup tip explains what the MCP is, why, and how to connect ([5229221](https://github.com/mfaddis01/lumibot/commit/5229221a5dbd7d0fd48e911aa201a4c8ddd5f9b7))
* BotSpot tips when a bot starts or crashes on your computer, and a tearsheet footer ([b0beea2](https://github.com/mfaddis01/lumibot/commit/b0beea2568431a235f93bd9053df00fad4af6950))
* **docs,seo:** add Top-12 CCXT index links, CTR broker titles, and PostHog destination A/B test ([166237e](https://github.com/mfaddis01/lumibot/commit/166237ec416db0df7e72282fcfd0b9b9a218b70b))
* **docs:** route Challenge A/B control to [#663530](https://github.com/mfaddis01/lumibot/issues/663530) winning /agents & /marketplace and retire /sales ([8a8eca3](https://github.com/mfaddis01/lumibot/commit/8a8eca3da2a18a0165f742da385ca60b5dfe36bc))
* **evals,release:** double LumiBot agent eval catalog to 84 cases (84/84 pass), bump 4.6.113, refresh qualification receipt & CHANGELOG ([b430498](https://github.com/mfaddis01/lumibot/commit/b430498ff04a06ab8ca39a05d37078a8cabf3b51))
* **live:** support persistent state file and SIGTERM graceful flush for always-on bots ([065371a](https://github.com/mfaddis01/lumibot/commit/065371ae1fc7a012606e3ee9e69402f79c9eb760))
* **metamask:** complete LumiBot broker and data source feature parity ([61c3931](https://github.com/mfaddis01/lumibot/commit/61c3931f2e4a7175ebf7ac7d7e01398cbd8ccdb9))
* one-time BotSpot tips where people get stuck, with what, why and how ([091a467](https://github.com/mfaddis01/lumibot/commit/091a467cd3ed2998ddfec9d14e5b6fbcb620d350))
* **tradelocker:** add reviewed demo adapter and supervised routing probe ([4aed228](https://github.com/mfaddis01/lumibot/commit/4aed2284d9557531290df1206bb77a48e0164ed4))


### Bug Fixes

* **4.6.86 CI:** lazy index-root import; memo test compares with the no-reuse path in-process ([1ab7efc](https://github.com/mfaddis01/lumibot/commit/1ab7efcafd2355d3d2f8518cd81fe367b198e92b))
* accept Decimal quotes when valuing Discord summary positions ([71b0188](https://github.com/mfaddis01/lumibot/commit/71b018816b09cdc7ec4a6d6c681ade926ca2ed84))
* **agents:** add DecisionResult.has_refusal and optional default= fallback on decision accessors ([10b7697](https://github.com/mfaddis01/lumibot/commit/10b7697d2ef550e8efa58219820f5f72f5e705a3))
* **agents:** emit Gemini type=image blocks, add Kalshi Fast Decision example & docs, refresh 4.6.121 release scope ([614dd50](https://github.com/mfaddis01/lumibot/commit/614dd50fa17512a0b9c068417a18a4d297c8ca14))
* **agents:** fix Gemini /v1beta/decisions wire format, add 4 Fast Decision examples, and upgrade Sphinx docs ([3c502c2](https://github.com/mfaddis01/lumibot/commit/3c502c22333ff4d62dca73b8e2a5cd29201dce99))
* **agents:** guard _derive_warnings against non-dict tool error payloads ([27628ad](https://github.com/mfaddis01/lumibot/commit/27628ad05d7e211dca733ba64941e4dd4115fd94))
* **agents:** ignore ephemeral decision/action UUIDs in AgentReplayCache keys so multi-bar warm replay hits 100% ([273f937](https://github.com/mfaddis01/lumibot/commit/273f93750481ff62499d5c57690d7506684c3795))
* **agents:** let a complete backtest account snapshot stand in for initial account reads ([4a25995](https://github.com/mfaddis01/lumibot/commit/4a25995b218cffac86932506b06288160a9b959d))
* **agents:** mark orders_wait_for_terminal replay_on_cache=True for deterministic multi-bar warm replay ([79ea7ee](https://github.com/mfaddis01/lumibot/commit/79ea7eeec999ef42cf1556fe9f6e6bc174ca59be))
* **agents:** parse first JSON object in ChatGPT decisions responses with trailing text ([4c9a0b9](https://github.com/mfaddis01/lumibot/commit/4c9a0b9e261e8d07a92bfae81617987247088446))
* **agents:** pin family resolution before releasing single-flight; docs meta description ([f98e441](https://github.com/mfaddis01/lumibot/commit/f98e441ed4663eb03e6d2aadf63cb2d40731ed3a))
* **agents:** skip failed/rejected cold-run tool calls during warm cache replay ([d108dd2](https://github.com/mfaddis01/lumibot/commit/d108dd2c2408d45341f6111e88a2023d2287b6f2))
* **alpaca,options:** point-in-time option chains and empty-expiry delta-walk bailout ([d373099](https://github.com/mfaddis01/lumibot/commit/d373099d21771996b85d09a793a6140f0f516b79))
* **alpaca:** read legless and nested bracket/OTO/OCO orders without crashing ([8066212](https://github.com/mfaddis01/lumibot/commit/8066212304a7045a34b25e0da555e2974d31fcae))
* **alpaca:** send market mleg when all legs are market and no package price ([7f5c0b2](https://github.com/mfaddis01/lumibot/commit/7f5c0b22721799e1239ded96cee4982b959a87ca))
* apply asset multiplier to Discord account summary position values ([a28e890](https://github.com/mfaddis01/lumibot/commit/a28e890f41204d3a3f57c5ef6980821b326e42aa)), closes [#1338](https://github.com/mfaddis01/lumibot/issues/1338)
* **backtest:** check polars DataFrame with isinstance ([#1267](https://github.com/mfaddis01/lumibot/issues/1267)) ([fd2294d](https://github.com/mfaddis01/lumibot/commit/fd2294d72ecb9986d89978b0b5d53e80cea50fe6))
* **backtest:** crypto daily bars never show the unfinished UTC day ([a9c4f4a](https://github.com/mfaddis01/lumibot/commit/a9c4f4aacea51abd87df9549b102054f0a2d3913))
* **backtest:** data the strategy supplies in pandas_data wins over a routing map ([98ac71a](https://github.com/mfaddis01/lumibot/commit/98ac71a6fc59ce85a5df4ed2788dc2212d1f6629))
* **backtest:** eliminate DST AmbiguousTimeError/NonExistentTimeError crashes in tz_localize and floor ([64294d9](https://github.com/mfaddis01/lumibot/commit/64294d9101937bd201020449d400cfa77dd757ab))
* **backtest:** enforce next-price fills (no past-bar fallback), DST fall-back safety, and Polars benchmark guard ([34b33c0](https://github.com/mfaddis01/lumibot/commit/34b33c0aab32f51065af5d3c16b6e9f05f1c1f0e))
* **backtesting,ibkr,broker:** address PR [#1371](https://github.com/mfaddis01/lumibot/issues/1371) CodeRabbit findings with TDD tests ([fd67855](https://github.com/mfaddis01/lumibot/commit/fd67855e8346daa2e90d837c29b06e0e8ba05395))
* **backtesting:** keep valuing a held symbol that stops being priceable ([e443ec6](https://github.com/mfaddis01/lumibot/commit/e443ec65e4e24984dfd3424f7121990661c758d7))
* **backtesting:** resolve PR [#1371](https://github.com/mfaddis01/lumibot/issues/1371) CI failures and all CodeRabbit review findings ([a4744e5](https://github.com/mfaddis01/lumibot/commit/a4744e5e495a4baa63aa98ff46cd347666c4c1b7))
* **backtest:** keep non-crypto daily reads unchanged; N crypto daily bars; fill at the current UTC day's open ([f7ce27e](https://github.com/mfaddis01/lumibot/commit/f7ce27e2864a0ad002cb458b111855ca67fa3915))
* **backtest:** the benchmark comparison line never fails or stalls a finished backtest ([04b2f7a](https://github.com/mfaddis01/lumibot/commit/04b2f7a58f1268fdb4c4702b0324030d5dad2297))
* **ccxt:** honor Phemex scoped order reads with stream and skip stale code 10500 symbols ([06902a7](https://github.com/mfaddis01/lumibot/commit/06902a7e7265e8fb7961739cc97b7a95c55a53d8))
* **ccxt:** Phemex hedge-mode cancel and amend resend once on 20004 ([1393171](https://github.com/mfaddis01/lumibot/commit/13931717a668e19e99c9fc8ce47608d245ba9aec))
* **ci,docs:** fix all 4 unit-test failures on PR [#1368](https://github.com/mfaddis01/lumibot/issues/1368) and tag both 60/40 PostHog A/B arms ([47405ce](https://github.com/mfaddis01/lumibot/commit/47405ce724e2bb1031a9b332f464bb6407b70418))
* **docs:** replace withdrawn Marketplace strategy UUIDs with /marketplace links ([850e440](https://github.com/mfaddis01/lumibot/commit/850e440e6ed1ec2757bfb00daa67e11f8d7c9322))
* **executor:** serialize live crash cleanup before StrategyExecutor.run exits ([e1c091a](https://github.com/mfaddis01/lumibot/commit/e1c091a9277fa26f67e90529bfc1ce3460b6f5c4))
* get_historical_prices_for_assets accepts the documented quote asset ([f7f6af1](https://github.com/mfaddis01/lumibot/commit/f7f6af19ac4d3eb6fd97ec2b4c3ec425f10c9d44))
* IBKR daily gap marker age uses the exchange calendar date ([678730f](https://github.com/mfaddis01/lumibot/commit/678730ff74c2f34d9256fe640274498406d9ff30))
* **ibkr:** prefer CASH/CMDTY secTypes and match quote currency for forex conids ([619d961](https://github.com/mfaddis01/lumibot/commit/619d961c7fc47eaec4d1b407547e6d8cd5a8ef15))
* **ibkr:** preserve underlying contract metadata error detail when all candidates fail ([19c0a6f](https://github.com/mfaddis01/lumibot/commit/19c0a6f87457c1ea8476a4ffa52fb0ea04308300))
* **kalshi:** keep the documented error code on a failed order write ([ef71c38](https://github.com/mfaddis01/lumibot/commit/ef71c38a4b022779dc18d411fac0dcc9cecb5f42))
* **live,schwab,orders:** harden startup dividends, crash exit, OrderStatus, cancel_orders, and Schwab lifecycle (4.6.120) ([e4f7d31](https://github.com/mfaddis01/lumibot/commit/e4f7d31a6c2173183f9449aa447a4e36af45ca14))
* **live,schwab:** prevent persistent state rewind, preserve set/Chains, and recover filled Schwab orders from cancelling (4.6.119) ([6254078](https://github.com/mfaddis01/lumibot/commit/62540782edef82ab510f8e3bd75808279194daa8))
* **metamask:** accept compact transaction-requests POST reply (live AWAITING_MFA) ([bcdeb43](https://github.com/mfaddis01/lumibot/commit/bcdeb43b626efcf73d14ca341e1c13e56eecc4af))
* **metamask:** address deep review findings, ContractSpec/size rules, and CI gates ([cdb1f50](https://github.com/mfaddis01/lumibot/commit/cdb1f50f7df9e971ed92d0cd2a1da768e4be5824))
* **metamask:** address second CodeRabbit review findings and late-fill invariants ([96c99ff](https://github.com/mfaddis01/lumibot/commit/96c99fffce85f46b0813c39d8aa6782d87c040a8))
* **metamask:** harden bracket exit reconciliation, cancel resume guard, and clock-skew fill window ([32f2d98](https://github.com/mfaddis01/lumibot/commit/32f2d989c3fd9a84643239377196e8459c1015a0))
* **metamask:** isolate entry/sibling exit observations and guard fill cursor ([5631ddc](https://github.com/mfaddis01/lumibot/commit/5631ddcdf8af47bf007ed0cb0d2a21499ddb43a5))
* **metamask:** isolate polling observations and bound settled group fill discovery ([a7a6939](https://github.com/mfaddis01/lumibot/commit/a7a6939a2e13c69cc320db2e8d66de6b55afdf0a))
* **metamask:** keep Hyperliquid prices above 99999 on whole numbers ([a2d15a2](https://github.com/mfaddis01/lumibot/commit/a2d15a24e00cd83ee50c8360f07938131b0d5c70))
* **options,alpaca,backtesting:** address PR [#1373](https://github.com/mfaddis01/lumibot/issues/1373) CI, CodeRabbit findings & bulk option batching ([1922c36](https://github.com/mfaddis01/lumibot/commit/1922c36a0d848036e38c4171222174c6d9586f11))
* **options,alpaca,strategy:** address PR [#1373](https://github.com/mfaddis01/lumibot/issues/1373) CodeRabbit follow-up review findings ([dfd3fd1](https://github.com/mfaddis01/lumibot/commit/dfd3fd1e215f8a94c8dae84e56511ea96bfcc066))
* **options,backtesting:** guard None orders, fix daily synthetic quotes, and speed up expiry/delta search ([6a7a7de](https://github.com/mfaddis01/lumibot/commit/6a7a7de2d426c3d6a9603e4dd8b26e4e53c8d467))
* **options,strategy,alpaca:** leave untried fallback expiries uncached & isolate bulk prefetch ([b7dac9b](https://github.com/mfaddis01/lumibot/commit/b7dac9b337bbc639fc9d2f021a2436e5d8a0d5eb))
* **options:** address CodeRabbit review on speculative smile isolation, chunked backfill markers, and reach-back errors ([25251b3](https://github.com/mfaddis01/lumibot/commit/25251b3a12f0d217141f9040a6f52a852bed9a15))
* **options:** find_strike_for_delta searches every listed strike ([b39bda0](https://github.com/mfaddis01/lumibot/commit/b39bda0c0b237cc64da156e7f508d7012ad88dd9))
* **projectx:** a strategy owns only the orders it placed; never cancels the person's own orders ([2e9a108](https://github.com/mfaddis01/lumibot/commit/2e9a108f2b661fc48044508bc27ea61048471227))
* **projectx:** a throttled fill keeps the exchange root (ES, NQ), not the internal one ([010746e](https://github.com/mfaddis01/lumibot/commit/010746e3223068f13fd11226025ef4e835b34342))
* **projectx:** one-order reads for chart cancel/modify, fresh read after a write ([6bb6700](https://github.com/mfaddis01/lumibot/commit/6bb6700d859571b577ae6f96e57871da65a08d02))
* **projectx:** parse history bar times as ISO 8601 ([a6cc4e0](https://github.com/mfaddis01/lumibot/commit/a6cc4e0a0c3a272cd677a4691fae88263aa67338))
* **projectx:** restarted bot keeps its own orders by launcher owner; keep other local strategies' orders ([2445b25](https://github.com/mfaddis01/lumibot/commit/2445b258fcc8af4c3ca1a04fcd33095ac1c1007a))
* **queue:** a downloader request whose queue never moves fails with a plain reason ([544828c](https://github.com/mfaddis01/lumibot/commit/544828c0e04d26ce005a6ab966c9dd789f374eec))
* **queue:** stall status update used undefined names ([61966ae](https://github.com/mfaddis01/lumibot/commit/61966ae19d38265c80d2b74e52f4e59cd749d0c2))
* round option strikes when building Tradier and Schwab OCC symbols ([4959a62](https://github.com/mfaddis01/lumibot/commit/4959a621b56b35bad01a4ba0eb9fda2c2b7ca8b5))
* **schwab:** classify internal cash JOURNAL transfers as external cash flows and log redacted unresolved audit rows ([28557ca](https://github.com/mfaddis01/lumibot/commit/28557cae334d6da6424d3dd7fa2391260d0d3d62))
* **skills:** restore 'Never apply a timezone offset twice' capitalization and record 4.6.113 source-compatibility anchor ([fb1b1d0](https://github.com/mfaddis01/lumibot/commit/fb1b1d0b0a737fb9d8eaf595eb708e996548a07d))
* **tips:** crash tip promises a platform restart only for always-on bots ([6dc1300](https://github.com/mfaddis01/lumibot/commit/6dc13008e3418cc2b393c36ec6ae8b928267484b))


### Performance Improvements

* **agents:** add bounded in-run read_document URL cache, raise page cap to 8,000 chars, and add anti-lookahead YouTube/news/filing evals ([d6a9454](https://github.com/mfaddis01/lumibot/commit/d6a9454647853a572fad55ec8b178d6464d85796))
* **agents:** compact Turn-1 tool schemas/context, bound tool responses, add tool-group scoping, and make pure-Python gating first-class ([b6057c6](https://github.com/mfaddis01/lumibot/commit/b6057c6b9ea8be1be213927a26c7bd036dba248c))
* **agents:** raise read_document page size to 16K default / 32K max ([2de8d2a](https://github.com/mfaddis01/lumibot/commit/2de8d2ada60072fe42bc5b7143430c359048e3c2))
* **backtesting:** optimize 1M option, VIX, and high-trade-count hot loops (Wave 1A) ([6755051](https://github.com/mfaddis01/lumibot/commit/675505197476c9b17f00306e1a4d6142c198c74c))
* **backtest:** multi-asset engine speedups, lazy imports, and live bundled option cache ([8bf0387](https://github.com/mfaddis01/lumibot/commit/8bf03872f127b2554c531679beb4b6af25ddc880))
* **options:** batch Alpaca sibling-strike scans, expiry validation probes, and empty backfill/reach-back ([bc14dbd](https://github.com/mfaddis01/lumibot/commit/bc14dbd63486997106e2445564548e66a97a3d72))
* **shared-bar-cache:** skip redundant disk re-decode and double Parquet encode on remote upload ([2124911](https://github.com/mfaddis01/lumibot/commit/2124911944eb3ab0caf6bac8dbf4cf8b50127c3a))

## Personal application changelog

## Unreleased

At bootstrap, no personal release had been published and VERSION recorded the
initial source-version target 0.1.0. A source version is not runtime qualification,
a running service, a deployment approval, or permission to trade. Release Please
proposes release entries in owner-reviewed release PRs; actual tag/release
publication must be verified independently.

Upstream LumiBot v4.6.64 retains its own version and changelog unchanged.
