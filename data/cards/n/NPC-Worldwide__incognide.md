# NPC-Worldwide/incognide

⭐ 526 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 组织维护

**面向开发者的可平铺工作区 IDE，集成聊天、代码、文档与 AI 代理**

基于 Electron 的桌面应用（Linux/macOS/Windows 安装包），将聊天、代码编辑、终端、网页浏览、PDF、Office 文档、3D 模型查看整合进可平铺的工作区，支持路径组织与自动保存。AI 部分包括：代理管理、定时任务、MCP 服务器集成、知识图谱演化、记忆提取与上下文压缩，以及用对话数据微调文本模型。首次启动向导可选 No AI（纯工作区，无模型调用）、Cloud AI 或 Local AI 三种模式；本地通过探测 Ollama/LM Studio/llama.cpp/oMLX 的端口与二进制路径接入，云端通过 API key 接入多家 OpenAI 兼容服务。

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

- 聊天、代码、终端、浏览器、PDF、Office 文档统一平铺工作区，各标签独立状态
- 代理管理与定时任务，支持 MCP 服务器集成、记忆审批与知识图谱演化
- 本地模型接入探测 Ollama/LM Studio/llama.cpp/oMLX，支持直接加载 GGUF/GGUF 文件
- 可选 No AI 模式，纯工作区功能不调用任何模型

## 适用场景

- 在单一工作区内编写代码、查资料、标注 PDF 并编辑 Office 文档
- 接入本地或云端 LLM 进行对话并管理多个代理
- 用定时任务自动化记忆提取与知识图谱维护
- 用自有对话数据微调文本模型

## 场景标签

`知识图谱` `微调` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.
> L44:  - **Local AI** — Ollama / LM Studio / llama.cpp / oMLX running on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 473 --> 530
    line [478, 479, 480, 486, 477, 494, 496, 497, 498, 499, 500, 522, 523, 525, 526, 526]
```

2026-10-29 478 → 2026-12-01 526（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6e6e5d6eceac` · [字段定义](../../DATASET.md)*
