# andrewbakercloudscale/claude-burst

⭐ 19 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/andrewbakercloudscale/claude-burst) · [官网](https://andrewbaker.ninja/2026/08/28/two-prices-for-the-same-model-building-claude-burst/) · 个人维护

**Mac 上全天运行 Claude Code/Codex 的本地网关与运维层**

一个运行在 macOS 上的本地网关，插在 Claude Code（及 Codex CLI/桌面版）与 Anthropic API 之间：订阅优先路由并溢出到 GLM/OpenRouter/Bedrock，按仓库自适应学习的免停顿压缩，并行会话协调与 HANDOFF.md 交接，合盖保活并自动接入热点以支持 Remote Control，另提供成本/健康仪表盘与审计日志。通过一行 curl 脚本或 git clone 源码安装（需 Go 1.23+、Xcode CLT），作者自述为仅 macOS、实验阶段。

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

- 本地网关透明接入 Claude Code，订阅优先路由并溢出到 GLM/OpenRouter/Bedrock
- 按仓库近 14 天数据自学习的压缩时机策略
- 并行会话协调与 HANDOFF.md 会话交接
- 合盖保活、热点自动接入与支持控制台（修复/诊断/旁路）

## 适用场景

- Pro/Max 订阅下长时间使用 Claude Code 撞限额时继续工作
- 多会话并行开发需要会话间交接与上下文管理
- 合盖移动中保持远程会话不中断

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Claude Burst: the missing control plane for Claude Code (and Codex)
> L29: The ops layer for running Claude Code all day on a Mac, and now OpenAI's Codex too: subscription-first routing with
> L49: Claude Burst is a local gateway that sits between Claude Code and Anthropic. **It is for** people who use Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "andrewbakercloudscale/claude-burst 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-18", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-26 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1a9d0d1b714c` · [字段定义](../../DATASET.md)*
