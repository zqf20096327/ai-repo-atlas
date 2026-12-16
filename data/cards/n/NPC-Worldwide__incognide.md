# NPC-Worldwide/incognide

⭐ 531 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 组织维护

**面向开发者的可平铺工作区应用：统一聊天/代码/文档/浏览并接入本地与云端模型**

Incognide 是一款覆盖 Linux/macOS/Windows 的桌面工作区应用，将聊天、代码编辑、终端、PDF 阅读与标注、网页浏览、3D 模型查看、LaTeX 编译和 Office 文档编辑整合进可平铺的标签化界面，支持路径式组织与自动保存的工作区恢复。AI 为可选路径：可在设置向导中选择无 AI（纯工作区）、通过 API key 接入云端模型，或探测本机的 Ollama/LM Studio/llama.cpp/oMLX 本地推理端点；另提供 agent 调度、记忆提取、知识图谱演化与基于对话数据的文本模型微调功能。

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

- 设置向导提供无 AI / 云端 API / 本地推理三种模式（L42-44）
- Model Manager 自动探测 Ollama、LM Studio、llama.cpp、oMLX 端点并可启停服务（L53-79）
- 支持 jinja 执行模板串联自然语言与代码的可复用工作流（L19）
- 可直接加载 GGUF/GGML 模型文件（依赖 llama.cpp/koboldcpp 已安装，L81）

## 适用场景

- 在同一窗口中完成写代码、跑终端、读 PDF、查资料而不切换应用
- 用本地模型做聊天与代码辅助，数据留在本机
- 管理多个 agent 的定时任务、团队上下文与 MCP 集成
- 把日常对话整理成数据用于微调自己的文本模型

## 场景标签

`AI 助手` `知识图谱` `微调` · 领域:对话与助手

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 12 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-16"]
    y-axis "stars" 494 --> 534
    line [497, 498, 499, 500, 522, 523, 525, 526, 528, 530, 531, 531]
```

2026-11-17 497 → 2026-12-16 531（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `0923561063e3` · [字段定义](../../DATASET.md)*
