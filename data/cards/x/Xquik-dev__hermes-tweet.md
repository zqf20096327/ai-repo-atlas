# Xquik-dev/hermes-tweet

⭐ 42 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**给 Hermes Agent 接入 X (Twitter) 搜索、监控与自动化操作的插件**

将 Xquik REST API 接入 Hermes Agent 的插件，暴露 182 个 OpenAPI 生成的端点，按 tweet_explore（本地目录检索、不调用 API）、tweet_read（读取类端点）与 tweet_action（私有/变更类端点，默认关闭）拆分为三个工具，并附带 Skill 与 /xstatus、/xtrends 两个斜杠命令。安装仅需一条 hermes plugins 命令与 XQUIK_API_KEY 环境变量；发帖、回复、粉丝导出等动作需设置 HERMES_TWEET_ENABLE_ACTIONS 并经逐次审批，凭据由插件在请求时注入，不作为工具参数传入。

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

- 182 个 OpenAPI 生成的端点，含 96 个付费读取与 21 个直连 MPP 路由
- 读取与写操作分工具：tweet_action 默认关闭并需逐次审批
- 仅依赖 Hermes 自带的 httpx，无需额外 Python 包
- 公开读取只需 Xquik API key，无需 X 开发者账号

## 适用场景

- 用自然语言让 agent 搜索推文并监控指定账号的新帖
- 导出账号的粉丝或关注列表
- 经审批流程让 agent 代为发帖与回复

## 场景标签

 · 领域:Agent 工具插件/社交媒体数据

## 证据(README 行号)

> L5: Hermes Tweet brings the Xquik API to Hermes agents.
> L22: hermes plugins install Xquik-dev/hermes-tweet --enable

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 7 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-20", "2026-12-03", "2026-12-09"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-11-10 37 → 2026-12-09 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dbf4e8543f55` · [字段定义](../../DATASET.md)*
