# NPC-Worldwide/incognide

⭐ 531 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 组织维护

**面向个人与团队的 AI 工作区桌面应用：聊天/代码/文档一体**

基于 Electron 的跨平台桌面工作区，将聊天、代码编辑、终端、PDF、浏览器、3D 查看、DOCX/XLSX/PPTX 编辑等整合为可平铺的多标签界面，支持路径化组织与自动保存工作区。AI 部分包括 agent 管理、定时任务、MCP 服务器集成、记忆提取与知识图谱演化，并可通过向导选择无 AI、云 API 或本地模型三种使用路径；本地支持 Ollama/LM Studio/llama.cpp/oMLX 端点探测与启停，云侧以 API key 接入多家 OpenAI 兼容路由。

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

- 多类型面板（聊天/编辑器/PDF/浏览器/终端/3D）可平铺且各标签独立保持状态
- Model Manager 自动探测本地推理服务（Ollama/LM Studio/llama.cpp/oMLX）并提供启停按钮
- 提供无 AI 模式（仅工作区，无模型调用）
- 支持基于对话与记忆数据微调文本模型

## 适用场景

- 把聊天、编码、文档阅读和网页浏览集中到一个工作区
- 用本地 Ollama/llama.cpp 模型离线驱动 agent 与聊天
- 通过定时任务自动执行记忆提取与知识图谱更新

## 场景标签

`知识图谱` `微调` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.
> L44:  - **Local AI** — Ollama / LM Studio / llama.cpp / oMLX running on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-11"]
    y-axis "stars" 493 --> 534
    line [496, 497, 498, 499, 500, 522, 523, 525, 526, 528, 530, 531, 531]
```

2026-11-12 496 → 2026-12-11 531（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `44deb37c017f` · [字段定义](../../DATASET.md)*
