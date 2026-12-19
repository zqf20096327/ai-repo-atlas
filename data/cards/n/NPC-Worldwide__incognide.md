# NPC-Worldwide/incognide

⭐ 532 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/NPC-Worldwide/incognide) · [官网](https://incognide.com) · 个人维护

**本地数据自主的 AI 工作区应用：整合聊天、代码、文档与浏览**

基于 Electron 的桌面工作区应用，将聊天、代码编辑、文档、网页浏览和媒体查看组织为可平铺的多标签工作区，每个标签保持独立状态，支持自动保存与路径式组织。AI 部分提供代理管理、定时任务、MCP 服务器集成、知识图谱演化和记忆提取调度；可在设置向导中选择无 AI 纯工作区模式，因此去掉 AI 仍可作为普通工作区使用。提供 Linux/macOS/Windows 安装包，通过向导接入云端 API key 或本地推理服务。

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

- 设置向导提供 No AI / Cloud AI / Local AI 三种使用路径
- Model Manager 自动探测 Ollama、LM Studio、llama.cpp、oMLX 等本地服务并提供启停控制
- 管理代理定时任务、MCP 集成与知识图谱演化
- 支持 GGUF/GGML 模型文件直接加载（需 llama.cpp 或 koboldcpp）

## 适用场景

- 在单一桌面应用内完成聊天、编码、写文档和上网查资料
- 接入本地 Ollama/llama.cpp 服务运行模型
- 用对话数据微调文本模型并管理知识图谱

## 场景标签

`AI 助手` `知识图谱` `微调` · 领域:对话与助手

## 证据(README 行号)

> L13: Incognide unifies chat, code, documents, web browsing, and media into a tileable workspace with intelligent context
> L41: 4. **Usage path** — pick one of:
> L42:  - **No AI** — workspace only (files, code, browsers, terminals, docs, maps). No model calls.

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/incognide 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 496 --> 535
    line [499, 500, 522, 523, 525, 526, 528, 530, 531, 532, 532]
```

2026-11-20 499 → 2026-12-19 532（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1c1b7e0f5851` · [字段定义](../../DATASET.md)*
