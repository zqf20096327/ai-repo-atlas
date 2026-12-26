# Onelevenvy/flock

⭐ 1,133 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Onelevenvy/flock) · 个人维护 · 中文 README

**给开发者/用户的桌面多 Agent 编排器：可视化工作流与沙箱执行**

基于 Rust、Tauri 与 React 构建的桌面多 Agent harness，底层使用作者自研的 langgraph-rust（LangGraph 的 Rust 实现）。提供 ReactFlow 可视化工作流编辑器（10 种节点类型）、内置 Agent（粘贴 API Key 即用）、沙箱容器与 VNC 桌面流、浏览器自动化（Playwright）、MCP 服务器接入、Cron 定时任务与工具调用人工审批机制。由 Python 后端完全重写为 Rust 原生桌面应用，旧 Python 代码保留在 legacy/python 分支。安装需 Rust 1.77.2+ 与 Node.js 18+，通过源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReactFlow 可视化工作流编辑器，含 10 种节点类型与执行历史
- 沙箱容器执行与 VNC 桌面流式查看，支持人工接管
- 接入 MCP 服务器，所有助手与工作流自动继承工具 schema
- Cron 定时任务与 HITL 工具审批机制

## 适用场景

- 用可视化画布编排多步骤 Agent 流水线
- 让 Agent 在沙箱中执行文件操作、bash 命令和网页浏览
- 用 Cron 定时自动执行日常报告或文件汇总任务
- 连接第三方 MCP 服务器扩展 Agent 工具能力

## 场景标签

`Agent 框架` `多智能体` `浏览器自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: A desktop multi-agent harness built with Rust, Tauri, and React, powered by langgraph-rust.
> L27: Flock is more than just a chat client. It's a comprehensive **multi-agent harness** combined with a powerful **Visu
> L61: * **Out of the box**: No external CLI tools to download or configure. Paste any API Key (OpenAI, Gemini, Anthropic 

## 星数曲线

```mermaid
xychart-beta
    title "Onelevenvy/flock 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 1128 --> 1134
    line [1131, 1130, 1131, 1129, 1130, 1131, 1132, 1133, 1132, 1133, 1133]
```

2026-11-27 1,131 → 2026-12-26 1,133（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f95c652672eb` · [字段定义](../../DATASET.md)*
