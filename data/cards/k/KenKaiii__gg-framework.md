# KenKaiii/gg-framework

⭐ 330 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/KenKaiii/gg-framework) · [官网](https://www.kenkais.com) · 个人维护 · 中文 README

**复用已有 AI 订阅的桌面编码 agent（GG Coder）**

GG Coder 是一款桌面编码 agent 应用，作者定位为在既有 AI 订阅额度内完成编码工作。功能包括代码 agent、上下文记忆的 Chat、GG Goals 多 worker 目标执行与 GG Motion 视频生成。Provider 接入覆盖 Claude、ChatGPT、Kimi Code、MiniMax、MiMo 订阅、任意 API key 与本地模型。附带 Agent Steroids（本地真实开源代码搜索）与 Ken Autopilot（执行至验证完成）。安装提供 macOS/Windows/Linux 桌面包，框架层拆为多个 npm 包供自建 agent 使用，AGPL-3.0 许可。README 含与 19 个其他 agent 的自测对比表。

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

- 支持 Claude、ChatGPT、Kimi Code、MiniMax、MiMo 订阅、任意 API key 与本地模型接入
- 框架拆分为 gg-ai/gg-agent/gg-core/gg-engine 等可独立安装的 npm 包
- 提供 macOS dmg、Windows exe、Linux deb/rpm 桌面安装包
- 附带本地开源代码搜索与多 worker 目标执行功能

## 适用场景

- 用已有的 AI 订阅驱动编码 agent 完成开发任务
- 在自己的应用中复用其 agent 引擎与 provider 接入包
- 通过命令行版本在终端使用编码 agent

## 场景标签

`编码 Agent` `Agent 框架` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L19: GG Coder is a desktop coding agent that gets more out of the AI subscription you already pay for.
> L96: - **@kenkaiiii/gg-engine**: The coding agent, sessions, and tools behind the app and CLI.
> L103: npm install @kenkaiiii/gg-ai @kenkaiiii/gg-agent

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/gg-framework 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 291 --> 333
    line [294, 299, 302, 303, 308, 309, 308, 310, 311, 312, 313, 314, 317, 321, 322, 325, 327, 329, 330, 330]
```

2026-11-12 294 → 2026-12-11 330（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b6d8ce761057` · [字段定义](../../DATASET.md)*
