# cluster1900/apexo-code

⭐ 54 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cluster1900/apexo-code) · 个人维护 · 中文 README

**面向开发者的多端编码 agent：TUI/Web/桌面三合一**

Apexo 是一个通用编码 agent，以单一本地运行时同时提供终端 TUI、Web UI 和 Electron 桌面应用三种界面。核心机制包括自主目标循环（/goal）、多会话工作流、后台任务与子 agent 编排、跨会话持久项目记忆、macOS seatbelt/Linux bubblewrap 的命令沙箱以及生命周期 hooks。支持 Gemini、xAI Grok（OAuth 设备码登录）及任意 OpenAI 兼容端点，全部在本地运行、直连所配置的模型服务；npm 分发预构建 CLI，也可用 Bun 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地服务器支撑 TUI、Web、桌面三种界面
- 自主目标 /goal 与多会话工作流 /workflow
- OS 级命令沙箱（seatbelt/bubblewrap）与 hook 信任控制
- 支持 Gemini、xAI Grok OAuth 及任意 OpenAI 兼容端点

## 适用场景

- 在终端里让 agent 自主迭代完成带验证标准的编码目标
- 通过沙箱和权限控制在仓库中安全执行 shell 命令
- 连接自托管的 vLLM/Ollama 端点进行编码协作
- 跨会话保留项目记忆并在子会话中跑后台任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Apexo is a **general-purpose coding agent** with a unified terminal UI (TUI), web UI, and Electron desktop app powe
> L15: Rather than being tied to a single model vendor or acting as a thin wrapper, Apexo provides its own deeply engineer

## 星数曲线

```mermaid
xychart-beta
    title "cluster1900/apexo-code 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 30 --> 327
    line [303, 292, 287, 262, 263, 54, 54]
```

2026-11-18 303 → 2026-12-17 54（-249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8e341dae0e62` · [字段定义](../../DATASET.md)*
