# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X (Twitter) 插件：搜索推文、导出关注者、发布内容**

TweetClaw 是面向 OpenClaw agent 的 X (Twitter) 插件，将 Xquik 付费抓取 API 接入 agent 工具体系：通过 `explore` 本地目录查询 224 个 API 操作中的 192 个，`tweetclaw` 工具调用搜索、时间线、导出关注者、监控、发帖等端点。写入类调用须逐次审批，工具默认关闭需加入 tools.alsoAllow。计费走 Xquik API key 或 MPP 单次支付，不使用官方 X API。提供 ClawHub/npm/Skills.sh 安装途径。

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

- 接入 Xquik API：搜索、时间线读取、关注者/正在关注导出、监控、发帖回复
- 写入/私读/付费调用逐次审批，未授权工具默认不加载
- 免费本地目录 `explore` 无网络请求，标注每条 MPP 路由单价
- 支持 ClawHub、npm 版本锁定、Skills.sh SKILL.md 与 Nix 源安装

## 适用场景

- 让 OpenClaw agent 用自然语言搜索推文和监控账号/关键词
- 批量导出某账号的关注者列表（如抽奖/ giveaway 场景）
- 经审批后由 agent 代为发帖和回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: TweetClaw brings the Xquik API to OpenClaw.
> L7: Use this OpenClaw Twitter plugin by Xquik to search tweets, export followers & post.
> L20: openclaw plugins install clawhub:@xquik/tweetclaw

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-12-16", "2026-12-17"]
    y-axis "stars" 95 --> 99
    line [96, 97, 98, 98]
```

2026-11-18 96 → 2026-12-17 98（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f41e26290963` · [字段定义](../../DATASET.md)*
