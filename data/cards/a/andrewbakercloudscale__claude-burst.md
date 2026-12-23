# andrewbakercloudscale/claude-burst

⭐ 19 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/andrewbakercloudscale/claude-burst) · [官网](https://andrewbaker.ninja/2026/08/28/two-prices-for-the-same-model-building-claude-burst/) · 个人维护

**Mac 上全天运行 Claude Code/Codex 的本地网关运维层**

一个运行在 macOS 上的本地网关与控制面，位于 Claude Code 与 Anthropic 之间：按订阅优先路由，超限时溢出到 GLM/OpenRouter/Bedrock；提供免暂停的上下文压缩（按仓库过去 14 天自行学习压缩时机）、多并行会话的协调与 HANDOFF.md 交接、合盖保活并自动加入热点以支持 Remote Control，以及展示成本、健康与审计记录的仪表盘。通过 curl 脚本或 git clone 安装，仅支持 macOS，自述为实验性项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 订阅优先路由，超限溢出到 GLM/OpenRouter/Bedrock
- 按仓库自学习的免暂停上下文压缩策略
- 并行会话协调与 HANDOFF.md 交接机制
- 合盖保活与自动热点接入，附带独立支持控制台（端口 7789）

## 适用场景

- 在 Pro/Max 订阅限额内全天候连续使用 Claude Code
- 多个 Claude Code 会话在同一工作树并行协作与交接
- 合上笔记本盖子后保持远程会话继续运行
- 追踪每日 token 成本、延迟与各模型用量占比

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: The ops layer for running Claude Code all day on a Mac, and now OpenAI's Codex too: subscription-first routing with
> L49: Claude Burst is a local gateway that sits between Claude Code and Anthropic. **It is for** people who use Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "andrewbakercloudscale/claude-burst 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-18", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-24 17 → 2026-12-23 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `877d7846b636` · [字段定义](../../DATASET.md)*
