# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X/Twitter 插件：搜索推文、导出粉丝、代发内容**

把 Xquik 的 X (Twitter) REST API 接入 OpenClaw agent 运行时的插件：提供 `explore`（本地免费 API 目录检索）与 `tweetclaw`（调用 API 端点）两个工具，覆盖搜索、时间线读取、粉丝/关注导出、监控、发帖与回复等 192 个操作。安全机制包括工具默认关闭、写入与付费调用需逐次审批。依赖 Xquik API key 或 MPP 支付，按调用计费；插件非 MCP server，远程 MCP 客户端需另接 xquik.com/mcp 端点。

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

- 通过 openclaw plugins install 安装，覆盖 224 个 API 操作中的 192 个
- 写入/私读/付费调用触发逐次审批，工具默认不加载
- 免费 explore 本地目录检索，无需网络请求
- 支持 MPP 无账户按次付费与预充值两种计费路径

## 适用场景

- 让 agent 用自然语言搜索推文并导出粉丝列表
- 自动监控指定账号或关键词的新推文并推送事件
- 经审批代用户发帖、回复、点赞与发 DM
- 抽奖（giveaway）自动开奖与结果导出

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: TweetClaw brings the Xquik API to OpenClaw.
> L7: Use this OpenClaw Twitter plugin by Xquik to search tweets, export followers & post.
> L125: TweetClaw is an OpenClaw plugin, not an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-16", "2026-12-18"]
    y-axis "stars" 95 --> 99
    line [96, 97, 98, 98]
```

2026-11-19 96 → 2026-12-18 98（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `088f40d12454` · [字段定义](../../DATASET.md)*
