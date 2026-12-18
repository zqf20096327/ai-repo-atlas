# Xquik-dev/tweetclaw

⭐ 98 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X (Twitter) 插件：搜索推文、导出粉丝并代理发帖**

TweetClaw 把 Xquik REST API 接入 OpenClaw agent 运行时，提供 explore（本地目录搜索）与 tweetclaw（调用 API 端点）两个工具，覆盖搜索、时间线读取、粉丝/关注导出、监控、发帖回帖等 192 个操作。写入、私密读取与付费调用均触发逐次审批门控，未经批准不发布。计费走 Xquik 预付点数或 MPP 单次付费，非官方 X API；插件通过 ClawHub/npm 安装，也可经 skills.sh 安装 SKILL.md。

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

- 接入 Xquik API 的 224 个操作中 192 个可由 agent 调用
- explore 工具离线检索 API 目录，无网络请求
- 写入/私密读取/付费调用需逐次审批（OpenClaw 双门控）
- 支持 ClawHub、npm、固定版本与 Nix 源安装方式

## 适用场景

- 用自然语言让 agent 搜索推文并导出目标账号的粉丝列表
- 监控指定账号或关键词的新推文、回复与转推事件
- 经审批流程代用户发帖、回帖与 DM

## 场景标签

`网页抓取` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `54945ac34a2d` · [字段定义](../../DATASET.md)*
