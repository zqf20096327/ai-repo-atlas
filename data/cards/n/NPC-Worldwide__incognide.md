# NPC-Worldwide/incognide

⭐ 533 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 组织维护

**统一聊天、代码、文档、浏览与媒体的可平铺 AI 工作区**

Incognide 是一款跨 Linux/macOS/Windows 的桌面工作区应用，将聊天、代码编辑、终端、PDF 阅读、网页浏览、3D 模型查看与数据仪表盘整合进可平铺的标签界面，路径化组织与自动保存工作区支持恢复项目状态。AI 部分提供三条可选路径：无 AI 纯工作区、云端 API key 接入多厂商模型、本地接入 Ollama/LM Studio/llama.cpp/oMLX；还支持 agent 定时任务、MCP 服务器集成、知识图谱演化与记忆管理。安装为平台安装包直接下载运行。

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

- 聊天/代码/文档/浏览器/终端以独立状态标签共存于可平铺工作区
- 本地模型接入：探测 Ollama/LM Studio/llama.cpp/oMLX 端点并可启停，GGUF/GGUF 文件可在装 llama.cpp 或 koboldcpp 时直接加载
- 无 AI 模式可独立运行（不调用模型）
- agent 定时任务、MCP 集成、记忆提取与知识图谱演化

## 适用场景

- 在一个桌面工作区里同时管理代码、终端、PDF 与浏览器标签
- 用本地模型（Ollama 等）在无云依赖的环境下使用 AI 聊天与 agent
- 从对话数据构建知识图谱并调度记忆提取任务

## 场景标签

`AI 助手` `知识图谱` · 领域:对话与助手

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.
> L44:  - **Local AI** — Ollama / LM Studio / llama.cpp / oMLX running on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-30"]
    y-axis "stars" 525 --> 534
    line [526, 528, 530, 531, 532, 533]
```

2026-12-01 526 → 2026-12-30 533（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `cbc08e8374a4` · [字段定义](../../DATASET.md)*
