# Xquik-dev/hermes-tweet

⭐ 43 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**为 Hermes Agent 提供 X/Twitter 搜索、监控与导出的插件**

Xquik X (Twitter) 数据 API 的 Hermes Agent 插件，暴露 182 个 OpenAPI 端点，工具分为 tweet_explore（本地目录检索）、tweet_read（读端点）与 tweet_action（写/私有端点，默认关闭，需环境变量开启并逐次审批），附带 2 个 slash 命令与打包 Skill。读操作无需 X 账号或开发者账号，基于 Xquik 的按量计费 API key；写操作需绑定 X 账号。插件本体无额外 Python 依赖（复用 Hermes 自带 httpx）。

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

- 182 个 OpenAPI 端点，读/写分离为 tweet_read 与 tweet_action 两个工具
- 写操作默认关闭，执行前需用户审批；无 API key 时仅暴露目录检索工具
- 凭据在请求时注入，工具不接受凭据参数
- 提供 TwitterAPI.io 的路由迁移映射表

## 适用场景

- 让 Hermes Agent 按自然语言搜索推文、读取趋势
- 监控指定账号的新帖子并推送给我
- 批量导出某账号的关注者列表
- 通过已连接的 X 账号经审批后发推或回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: Use this Hermes Agent Twitter plugin by Xquik for Twitter search and monitoring.
> L26: hermes plugins install Xquik-dev/hermes-tweet --enable
> L107: |`tweet_explore`|Search the bundled catalog. Makes no API call.|

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-18", "2026-12-25"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-26 41 → 2026-12-25 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c09c470879eb` · [字段定义](../../DATASET.md)*
