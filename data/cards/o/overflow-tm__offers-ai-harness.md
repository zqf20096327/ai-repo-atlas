# overflow-tm/offers-ai-harness

⭐ 18 · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/overflow-tm/offers-ai-harness) · [官网](https://service.offers.jp/worker/ai-harness/) · 组织维护

**让 AI 编码代理调用 Offers 求职平台的技能集**

由 overflow inc. 提供的 Skill 集合，让用户在 Claude Code、Codex CLI 等 AI 编码代理中直接调用求职平台 Offers 的功能：基于个人档案检索匹配职位并分析契合度、按技能组合计算年薪行情区间并给出提薪技能建议、审查档案强弱项并在用户批准后更新 Offers 档案。通过 MCP 服务器（mcp.offers.jp/worker）通信，采用 OAuth 2.1 + PKCE 浏览器认证，需先注册 Offers 账号并登记技能/职种/职历。README 明确提示注入防护与数据边界规则，许可为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 Skill：职位匹配 /offers-job-match、年薪行情 /offers-career-check、档案审查与更新 /offers-profile-review
- 通过 MCP 服务器接入 Offers，提供 get_profile、search_jobs 等 7 个工具
- OAuth 2.1 + PKCE 认证，档案更新仅在用户明确批准后执行
- SKILL.md 内置提示注入防护与数据输出边界规则

## 适用场景

- 让 AI 代理根据我的技能和经验检索匹配的职位
- 查询同技能集在求职市场的年薪区间
- 让 AI 审查并改进我的 Offers 档案

## 场景标签

 · 领域:职业招聘/求职工具

## 证据(README 行号)

> L5: このリポジトリは、あなたが普段使っている AI コーディングエージェント（Claude Code, Codex CLI など）から Offers の機能を直接利用するための Skill セットを提供します。
> L46: このプラグインを使用すると、AI エージェントが Offers MCP サーバー（`https://mcp.offers.jp/worker`）と通信し、以下のデータを処理します。ご利用前に必ずご確認ください。
> L59: - 認証方式: OAuth 2.1 + PKCE（初回アクセス時にブラウザで認証）

## 星数曲线

```mermaid
xychart-beta
    title "overflow-tm/offers-ai-harness 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5cfd4d28e7c0` · [字段定义](../../DATASET.md)*
