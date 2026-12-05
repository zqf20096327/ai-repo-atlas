# Xquik-dev/tweetclaw

⭐ 97 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X (Twitter) 插件：搜索推文、导出粉丝、代发帖**

TweetClaw 是 OpenClaw 的 Twitter 插件，把 Xquik 的 REST API 接入 OpenClaw agent，提供两个工具：免费本地目录搜索 `explore` 和调用 API 端点的 `tweetclaw`，覆盖搜索、时间线、粉丝/关注导出、监控、发帖与 DM 等 192 个操作。写入与付费调用需经 OpenClaw 工具暴露开关和逐次审批两道门禁。依赖 Xquik 付费 API（预付积分或 MPP），非官方 X API，与 X Corp 无关联。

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

- 通过 OpenClaw agent 以自然语言搜索推文、导出粉丝与关注列表
- 两道安全门禁：工具需加入 alsoAllow，写入/付费/私有读取逐次审批
- 支持预付积分与 MPP（无账户按次支付）两种计费接入
- 轮询监控每 60 秒推送新推文/回复/转推事件，并提供 /xstatus、/xtrends 命令

## 适用场景

- 用 agent 批量搜索和抓取推文、导出账号粉丝列表
- 让 agent 代管 X 账号发帖回复（每步人工审批）
- 监控指定账号或关键词并接收事件通知
- 抽奖活动（giveaway）抽取与数据导出

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: # TweetClaw, the OpenClaw X (Twitter) Bot Plugin
> L5: TweetClaw brings the Xquik API to OpenClaw.
> L125: TweetClaw is an OpenClaw plugin, not an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-10", "2026-11-21", "2026-12-05"]
    y-axis "stars" 94 --> 98
    line [96, 95, 96, 97, 97]
```

2026-11-02 96 → 2026-12-05 97（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `aabcc59a8deb` · [字段定义](../../DATASET.md)*
