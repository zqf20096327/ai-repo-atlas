# jmstajim/NanoTeams

⭐ 36 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/jmstajim/NanoTeams) · [官网](https://github.com/jmstajim/NanoTeams/releases/) · 个人维护

**macOS 本地优先的 AI 编码代理与多智能体团队应用**

面向 Mac 开发者的本地优先 AI 编码应用：通过 Ollama、LM Studio 或 Splash 在设备上运行本地模型，提供编码助手对话、编码代理自动改码，以及按角色分工的多智能体团队（PM→技术负责人→工程师→审查等流水线）。Autovisor 可自主创建、调度、回答与审查任务；支持 MCP 工具服务器、外部代理（Claude Code 等）作为监督者、Bash 沙箱执行、屏幕控制、51 个内置工具与本地语义搜索。为原生 Swift/SwiftUI 应用，零第三方依赖，默认无遥测。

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

- 多智能体团队：角色分工、团队会议投票、跨团队任务委派
- Autovisor 自动监督者可自主创建/调度/回答/审查任务，带 3 小时默认休眠计时
- 支持 MCP 工具服务器与外部代理（Claude Code/Codex/Cursor）作为监督驱动，所有工具调用默认手动审批
- 51 个内置工具覆盖文件、终端、git、Xcode 构建测试与屏幕控制，纯本地运行无遥测

## 适用场景

- 在不联网/受 NDA 约束的环境下用本地模型完成编码任务
- 让一组 AI 角色按需求→设计→实现→审查的流程协作完成一个工程任务
- 外出时让 Autovisor 自主推进工作文件夹里的任务队列
- 接入已有的编码代理（如 Claude Code）作为监督者驱动本地模型干活

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: **NanoTeams is a free, open-source, local-first AI coding agent and multi-agent AI team app for macOS.** It runs 10
> L18: *Built for Mac developers who run local models in Ollama, LM Studio, or Splash and anyone whose code can't leave th

## 星数曲线

```mermaid
xychart-beta
    title "jmstajim/NanoTeams 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-13 35 → 2026-12-12 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7970549844d3` · [字段定义](../../DATASET.md)*
