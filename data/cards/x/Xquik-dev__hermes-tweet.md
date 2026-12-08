# Xquik-dev/hermes-tweet

⭐ 42 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**给 Hermes Agent 接入 X/Twitter 搜索、监控与发帖的插件**

将 Xquik REST API 封装为 Hermes Agent 插件，提供 182 个 OpenAPI 生成的端点，覆盖推文搜索、时间线读取、粉丝导出、账号监控与发帖回复。工具分为 tweet_explore（本地目录查询）、tweet_read（读端点）、tweet_action（私有/写操作，默认关闭，需环境变量启用并逐次审批）。读取仅需 Xquik API key，无需 X 官方开发者账号；运行依赖 Hermes 自带的 httpx，可经 PyPI 安装包补充。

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

- 182 个 OpenAPI 生成的 X 端点，读与写拆分为独立工具
- 写操作默认关闭，需环境变量开启并逐次用户审批
- 无需 X 官方开发者账号，公共读取仅用 Xquik API key
- 凭证在请求时注入，工具不接受凭据参数

## 适用场景

- 让 Hermes Agent 用自然语言搜索和监控 X 账号动态
- 导出指定账号的粉丝/关注列表
- 经审批流程让 Agent 代发推文或回复

## 场景标签

 · 领域:AI Agent 工具/社交媒体数据

## 证据(README 行号)

> L5: Hermes Tweet brings the Xquik API to Hermes agents.
> L96: The plugin bundles a Hermes Skill and 2 slash commands.
> L100: |`tweet_explore`|Search the bundled catalog. Makes no API call.|

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-20", "2026-12-03", "2026-12-08"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-11-08 37 → 2026-12-08 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b4bab1d4e2fe` · [字段定义](../../DATASET.md)*
