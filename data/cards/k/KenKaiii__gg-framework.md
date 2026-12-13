# KenKaiii/gg-framework

⭐ 331 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/KenKaiii/gg-framework) · [官网](https://www.kenkais.com) · 个人维护 · 中文 README

**桌面端编码 Agent：复用已有 AI 订阅降低用量消耗**

GG Coder 是一个桌面编码 Agent（附 CLI 与可复用 npm 包），定位为利用用户已付费的 AI 订阅完成编码任务。README 声称其向模型发送更少的内置指令、以更少请求完成任务，并给出 20 个 Agent 在同一模型上的 700 次运行对比表。功能包括 Ken Autopilot 验证、安全/合规/测试等一键检查、多项目 Play 通道、GG Goals、Chat、GG Motion 视频生成与 iPhone 端。提供 macOS/Windows/Linux 安装包，引擎包以 npm 包形式开放，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 Agent 同模型对比测试（700 次运行），附完整数据表
- 支持 Claude/ChatGPT/Kimi Code/MiniMax/MiMo 订阅、任意 API key 及本地模型
- Play 通道：将任务分发给各项目 coder 并监控 CI 与 PR
- 引擎拆分为 gg-ai/gg-agent/gg-core/gg-engine 等 npm 包供自建 Agent

## 适用场景

- 用已有订阅跑编码 Agent 并控制 token 用量
- 让 Agent 分发任务到多个项目并监控 CI 与 PR
- 基于其 npm 包自建编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: GG Coder is a desktop coding agent that gets more out of the AI subscription you already pay for.
> L110: - **@kenkaiiii/gg-engine**: The coding agent, sessions, and tools behind the app and CLI.

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/gg-framework 星数(近 19 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 300 --> 333
    line [302, 303, 308, 309, 308, 310, 311, 312, 313, 314, 317, 321, 322, 325, 327, 329, 330, 331, 331]
```

2026-11-14 302 → 2026-12-13 331（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `30073ddfa784` · [字段定义](../../DATASET.md)*
