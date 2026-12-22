# Xquik-dev/hermes-tweet

⭐ 43 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**为 Hermes Agent 接入 X (Twitter) 数据 API 的插件**

Hermes Agent 的 Twitter 插件，将 Xquik 的 X (Twitter) 数据 REST API 暴露给 agent：搜索与抓取推文、读取资料与趋势、监控账号、导出粉丝、发布推文与回复。提供 182 个 OpenAPI 生成的端点，分为 tweet_explore（本地目录检索）、tweet_read（读取）、tweet_action（写入/私有端点，默认关闭且需逐次批准）三个工具，并附带 2 个斜杠命令与 Hermes Skill。需注册 Xquik 并配置 API key，无 key 时仅暴露目录检索工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tweet_explore/tweet_read/tweet_action 三工具分层，写入默认关闭并要求批准
- 凭据不作为工具参数传入，运行时注入 XQUIK_API_KEY，敏感路由在目录中隐藏
- 支持 PyPI 包、插件命令安装与本地路径安装，唯一依赖 httpx 由 Hermes core 提供
- 提供远程 MCP 端点与 Guest Wallet / HTTP 402 直付等无账号访问方式

## 适用场景

- 让 Hermes agent 按关键词或日期搜索并汇总推文
- 监控指定账号的新发帖并推送通知
- 批量导出指定账号的粉丝列表
- 经批准流程自动发布推文或回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: Hermes Tweet brings the Xquik X (Twitter) data API to Hermes agents.
> L8: Use this Hermes Agent Twitter plugin by Xquik for Twitter search & monitoring.
> L101: The plugin bundles a Hermes Skill and 2 slash commands.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-18", "2026-12-22"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-23 41 → 2026-12-22 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b8725266d9b7` · [字段定义](../../DATASET.md)*
