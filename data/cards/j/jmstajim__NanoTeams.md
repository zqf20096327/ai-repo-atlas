# jmstajim/NanoTeams

⭐ 37 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/jmstajim/NanoTeams) · [官网](https://github.com/jmstajim/NanoTeams/releases/) · 个人维护

**macOS 本地优先的 AI 编程 Agent 与多智能体团队应用**

面向 Mac 开发者的本地优先 AI 编程 Agent 应用，通过 Ollama、LM Studio 或 Splash 在设备上运行本地模型，无云端、无 API key、无遥测。核心机制：Supervisor 创建任务，多个 AI 角色按 artifact 依赖逐步执行；Autovisor 可自主创建、调度、回答与审查任务；提供 54 个内置工具、MCP 服务器接入、Bash 执行（Seatbelt 沙箱）、屏幕控制、模型基准测试与文档读写。限制：仅支持 macOS 15.0+，需本地运行时，应用尚未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama/LM Studio/Splash 100% 本地运行，零遥测、无 API key
- Autovisor 自主监督：创建/调度/回答/审查任务，支持睡眠定时与超时唤醒
- Ultra Team 多角色流水线：规划、评审、实现、验证按 artifact 依赖协作
- 54 个内置工具，含 git/Xcode、Bash 沙箱、屏幕控制与视觉图像分析

## 适用场景

- 在 Mac 上用本地模型进行代码阅读、编辑与团队协作开发
- 代码或数据不能离开本机的隐私优先/NDA/隔离网络环境
- 让 Autovisor 自主监督工作目录并完成定时任务
- 接入 Claude Code 等外部 Agent 作为监督者驱动本地模型干活

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **NanoTeams is a free, open-source, local-first AI coding agent and multi-agent team app for macOS.** It runs 100% o
> L13: *Built for Mac developers running local models in Ollama, LM Studio, or Splash, and anyone whose code or personal d
> L35: You are the **Supervisor**: you create a task, and a team of AI roles executes it step by step via artifact depende

## 星数曲线

```mermaid
xychart-beta
    title "jmstajim/NanoTeams 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-27 35 → 2026-12-26 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `693785b3a152` · [字段定义](../../DATASET.md)*
