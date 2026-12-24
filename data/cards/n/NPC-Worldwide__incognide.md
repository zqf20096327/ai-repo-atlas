# NPC-Worldwide/incognide

⭐ 532 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 组织维护

**面向个人与团队的 AI 工作区桌面应用：整合聊天、代码与文档**

基于 Electron 的可平铺工作区应用，将聊天、代码编辑、终端、PDF、浏览器、3D 模型查看、LaTeX 编译与 DOCX/XLSX/PPTX 编辑整合到多标签界面，支持路径化组织与自动保存工作区。AI 侧提供 agent 管理、MCP Server 集成、知识图谱演化、记忆提取与微调数据整理；模型接入分三条路径：不启用 AI、云端 API key、本地运行时（Ollama/LM Studio/llama.cpp/oMLX）。提供 Linux/macOS/Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天、代码、终端、PDF、浏览器、3D 查看器整合为多标签工作区
- 三种使用路径：无 AI 纯工作区 / 云端 API key / 本地模型运行时
- 本地运行时自动探测（端口与二进制路径探测，带启停按钮）
- agent 定时任务、MCP Server 集成与知识图谱演化

## 适用场景

- 在一个窗口里完成写代码、查资料、读 PDF 和跑终端的完整工作流
- 用本地 Ollama/llama.cpp 模型在离线环境下使用 AI 功能
- 管理多个 agent 的定时任务与团队上下文
- 从对话数据中整理微调语料

## 场景标签

`知识图谱` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.
> L44:  - **Local AI** — Ollama / LM Studio / llama.cpp / oMLX running on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 497 --> 535
    line [500, 522, 523, 525, 526, 528, 530, 531, 532, 532]
```

2026-11-25 500 → 2026-12-24 532（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1a6770cdf804` · [字段定义](../../DATASET.md)*
