Section: 先说清三件事
Claim: 自研走 Meta Cloud API，不用找服务商；号码一旦上 API 就不能再用手机 App；现在量小先备验证，别等量上来才办。
Source: parent conversation (user has tech team, FB ads to WhatsApp, hundreds/day later)

Section: 开工前要备齐的东西
Claim: 公司验证材料、BM/WABA、专用号码、付款方式、公网 HTTPS 服务器、权限分工备齐了再动手，卡点不在写代码而在验证和号码。
Source: search results on business verification steps and Cloud API get-started prerequisites

Section: 官方文档地图
Claim: 技术只需盯住 7 个官方入口：总览、Get Started、Webhooks、发消息、System User token、Pricing、Messaging limits。
Source: browser.search result listing official docs URLs verbatim

Section: 接入步骤（8 步）
Claim: 建 App 加 WhatsApp 产品 -> 测试号跑通 -> 注册真实号码 -> System User 长期 token -> Webhook 收消息验签 -> 发消息接口 -> 模板审核 -> 企业验证后提限额上线。
Source: search results on Cloud API setup steps

Section: 广告进来的客户怎么接
Claim: 客户点广告先发消息才开 24 小时客服窗口；24 小时内回复才触发免费入口窗口；自由回复只能在客服窗口内，窗口外只能发已审核模板。
Source: search results on 24h window and free entry point

Section: 费用怎么算
Claim: 按条收费、只收商家发出的已送达消息、按类别和客户国家计价；每月每号 1000 条 service 免费；免费入口窗口内免 Meta 消息费；具体单价查官方 pricing 和 rate card，不用旧的按对话口径。
Source: search results on per-message pricing since 2025-07-01, Oct 2026 service charging, FEP extension report

Section: 防封和限额
Claim: 新号从 250 人/24h 起步，靠企业验证和高质量发送自动升档；质量评级掉到低会被限流甚至停用；只发给同意接收的人、不群发垃圾模板是底线。
Source: search results on tiers, quality rating, flagged/restricted

Section: 上线验收清单
Claim: 上线前逐项打勾：验签、重试、去重、窗口计时、模板状态、质量评级监控、备用号预案。
Source: synthesis of above
