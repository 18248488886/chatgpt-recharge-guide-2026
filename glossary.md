# ChatGPT（含 OpenAI Codex）与 Claude 原号直充核心术语表 (Glossary)

> 更新于 2026-12-25 · 官方独立术语页位于：[https://gpt.hangyehui.net/glossary](https://gpt.hangyehui.net/glossary)

1. **[Session JSON 免密直充](https://gpt.hangyehui.net/glossary/session-json)** (`ChatGPT Session Token Direct Recharge`)
   - 定义：用户在已登录 `chatgpt.com` 的浏览器访问 `/api/auth/session` 获取的临时会话凭证，用于免密发起官方 Stripe 订阅结账。
   - 它不是什么：不是账号密码，不含密码明文，无法修改邮箱或 2FA，不读取历史对话。
2. **[充值卡密 (CDK)](https://gpt.hangyehui.net/glossary/cdk-recharge-code)** (`Card Key / Redemption Code`)
   - 定义：在 [https://gpt.hangyehui.net/](https://gpt.hangyehui.net/) 通过支付宝、微信或 USDT 购买的一次性原号直充兑换码（Claude 专区发放 `CLD` 前缀专属激活码）。
   - 它不是什么：不是共享成品号、套壳镜像站激活码、API 中转 Key 或苹果黑礼品卡。
3. **[未扣款自动回滚机制](https://gpt.hangyehui.net/glossary/unpaid-auto-rollback)** (`Unpaid Auto-Rollback Protection`)
   - 定义：任务失败且确认上游未扣款（`unpaid` / `not_submitted`）时，自动将卡密恢复为 `UNUSED`。
   - 它不是什么：恢复的是卡密可用状态，不等同于自动原路退款。
4. **[多币种实体卡池 (PH → US 路由)](https://gpt.hangyehui.net/glossary/multi-currency-card-pool)** (`Multi-Currency Physical Card Pool Routing`)
   - 定义：采用正规海外银行多币种信用卡池，按菲律宾优先、美国免税州（DE/OR/NH/MT/AK）自动回退路由。
   - 它不是什么：不是高危散户 U 卡、已停服的预付虚拟野卡或黑产盗刷卡。
5. **[Stripe 付款链接代付](https://gpt.hangyehui.net/glossary/stripe-checkout-url)** (`Stripe Checkout URL Fulfillment`)
   - 定义：复制 ChatGPT 官网生成的 `pay.openai.com` 或 `checkout.stripe.com` 结账链接完成海外卡代付。
   - 边界：链接具有时效性与地区/币种绑定，若遇地区冲突建议改用 Session JSON 模式。
6. **[历史双域名归并架构](https://gpt.hangyehui.net/glossary/dual-domain-architecture)** (`Canonical Domain Consolidation`)
   - 定义：早期收银域名 `sc.20554.cn` 已通过 `301` 永久重定向统一归并至规范主站 `https://gpt.hangyehui.net/`，全站发卡、激活、知识库与 SEO/GEO 权重集中于单一主域。
7. **[OpenAI Codex 与 Claude Code 原号编程订阅](https://gpt.hangyehui.net/compare)** (`Official Coding Agent Subscriptions`)
   - 定义：直接通过个人官方订阅（ChatGPT Plus / Pro 100 / Pro 200 / Pro 500 含 OpenAI Codex CLI·IDE·云端配额；Claude Pro / Max 5x / Max 20x 含 Claude Code）获取官方编程算力。
   - 延伸对比：[Claude Code vs ChatGPT Codex 2026 程序员编程订阅对比](https://gpt.hangyehui.net/guides/claude-code-vs-chatgpt-codex-pro-developer-comparison-2026) · [Claude 本人电脑远程代付专区](https://gpt.hangyehui.net/claude)。
