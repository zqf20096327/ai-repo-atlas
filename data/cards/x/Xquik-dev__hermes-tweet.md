# Xquik-dev/hermes-tweet

⭐ 43 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**为 Hermes Agent 接入 Xquik X(Twitter) 数据 API 的插件**

Hermes Agent 的 X (Twitter) 插件，底层调用 Xquik 的 X 数据 API：提供搜索推文、读取时间线/回复/资料、查看趋势、导出关注者、创建账号监控与发布推文等能力，封装为 tweet_explore / tweet_read / tweet_action 三个工具及 /xstatus、/xtrends 两个斜杠命令。读取走 Xquik 自有基础设施，无需 X 账号或开发者账号；写操作默认关闭，需设置环境变量开启且每个动作前请求用户批准。按交付的唯去重结果计费，无免费层。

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

- 182 个 OpenAPI 生成的端点封装为三个 Hermes 工具（explore/read/action）
- 写操作默认关闭并逐动作请求批准，凭据在请求时注入
- 无 X 账号读取、预付 Guest Wallet 与 HTTP 402 按次付费三种接入路径
- 附带从 TwitterAPI.io 迁移的路由映射表

## 适用场景

- 让 Hermes Agent 按日期/关键词搜索并汇总推文
- 监控指定账号的新帖并通过 webhook 接收事件
- 批量导出某账号的关注者列表
- 通过 Agent 以批准流程发布推文与回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: Hermes Tweet brings the Xquik X (Twitter) data API to Hermes agents, documented at docs.xquik.com.
> L107: |`tweet_explore`|Search the bundled catalog. Makes no API call.|
> L167: - `tweet_action` requires `HERMES_TWEET_ENABLE_ACTIONS=true`.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-18", "2026-12-24"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-25 41 → 2026-12-24 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e3dc2bbd797` · [字段定义](../../DATASET.md)*
