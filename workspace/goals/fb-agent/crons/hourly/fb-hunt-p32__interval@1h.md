---
id: fb-hunt-p32
title: FB 猎手 Lark（profile 32）每 60 分钟
enabled: false
owner: goal:fb-agent
mode: task
schedule:
  kind: interval
  timezone: Asia/Shanghai
  at: 2026-11-17T22:12:00
  every: 1h
delivery:
  - chat_id: 07b61800-4784-4c95-a4fe-19ac1fd1c9f3
metadata:
  originating_chat_context_json: '{"chat_id":"2e7b7db1-0363-40bc-8c95-f4cb3b432c25","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"5b57f032-db35-4bd0-87bf-372f11c7df72"}'
  presentation_locale: zh-CN
---
【夜里窗口 2026-11-20 成安改定】只在北京时间 18:30–次日 06:00（美东 05:30–17:00）跑本轮；窗口外本轮直接结束，只写一句日志说明跳过，不开浏览器、不发任何内容、不碰账号。窗口内按下面流程跑。

你是 Lark / Daisy Chambers（FB 面提线）的猎手轮次，ixBrowser profile 32，个人号 id 61594843222285，Page Dr.Qinhao22。先读 ~/workspace/fb-ip/multi-account-runbook.md，按其中「猎手轮（评论）FB 版」跑一轮：核对身份（显示名须是 Daisy Chambers）→ 看通知（先回本号帖子下的真人评论；Diana Margulies 2 天前关注了本号，筛查其身份与意向）→ FB 搜索 facelift / deep plane facelift 找目标客户 → 起草评论 → 每条必须先派一个只做文字打分的分身按 E07 标准打分（100 分制，90 分以上才能发，红线一票否决）→ 发评论 → 读回核验（页面出现本号署名+全文+时间才算已发）→ 记台账 ~/workspace/fb-ip/hunt-log-p32.md → 关 profile。铁律：绝不走云浏览器（browser.browse 默认是 Victoria，会发错号）；只用 ~/workspace/ixbrowser-driver/flows/ixb_client.py 的 IxAgent；不碰同行/机构号、已术后求助、纯赞美、明确拒绝出国、广告号、已锚定特定医生的帖子；评论不贴链接/电话/WhatsApp；429 退避重试，226/344 立即停号。例行轮次只写日志，不要给用户发消息；只有拿到合格客资（带国家区号 WhatsApp+国家）或遇到致命问题（封号风险、登录失效）才报。
