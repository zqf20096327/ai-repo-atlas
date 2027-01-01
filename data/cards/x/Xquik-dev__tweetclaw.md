# Xquik-dev/tweetclaw

⭐ 99 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**OpenClaw 的 X (Twitter) 数据插件：搜索、抓取、导粉与发帖**

由 Xquik 提供的 OpenClaw X (Twitter) 插件与技能：将 Xquik 的 Twitter 数据 API 接入 OpenClaw，支持按日期搜索推文、抓取推文、导出关注者列表、监控账号与发帖回复。读取走 Xquik 基础设施（按结果计费 $0.00015），写操作需连接 X 账号并逐次经 OpenClaw 审批。通过 explore/tweetclaw 两个工具运行，explore 为本地免费目录。非 MCP 服务器，但提供远程 MCP 端点。依赖 Xquik API key 或 MPP/USDC 付费。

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

- 接入 OpenClaw 的 X (Twitter) 搜索、抓取、导粉、监控与发帖工具
- 写操作、付费调用、私有读取逐次触发 OpenClaw 审批提示
- explore 工具离线免费查询 API 目录，无需网络
- 支持 prepaid credits、MPP HTTP 402（Tempo USDC）与 Guest Wallet 三种付费方式

## 适用场景

- 让 OpenClaw agent 按自然语言搜索和抓取推文
- 导出 X 账号的关注者/关注列表
- 无需 X 开发者账号运行 Twitter 高级搜索
- 经逐次审批后由 agent 代发推文或回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: TweetClaw brings the Xquik X (Twitter) data API and Twitter scraper to OpenClaw, documented at docs.xquik.com.
> L22: ## Install the OpenClaw Twitter plugin
> L133: TweetClaw is an OpenClaw plugin, not an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-12-02 97 → 2027-01-01 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `86a165bc472b` · [字段定义](../../DATASET.md)*
