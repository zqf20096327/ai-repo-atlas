# miaotouy/aio-hub

⭐ 146 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/miaotouy/aio-hub) · [官网](http://aiohub-app.com) · 个人维护 · 中文 README

**本地优先个人 AI 工作站：多模型对话、Agent 运行时与工具集**

基于 Vue 3 + Bun 与 Electron/Tauri 的桌面端 AI 工作站。核心是对话工作区：统一上下文管道（正则清洗、RAG 检索、世界书、Token 限制等可排序处理器）、上下文压缩与 74 个宏，兼容 SillyTavern 正则/世界书/角色卡。同时提供 Agent 运行时（工具注册、审批策略、Agent Skills 渐进披露）、VCP 双向分布式节点协作，以及 OCR、网页蒸馏、Git、媒体生成、FFmpeg 等面向人的工具工作流。Windows/macOS/Linux 提供发行版安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一上下文管道：多阶段处理器可视化排序，兼容 SillyTavern 正则与世界书
- Agent 运行时：agentCallable 方法注册、审批策略、Agent Skills 渐进式披露
- VCP 双向互操作：本地能力注册为远端节点，远端插件桥接为本地工具
- 非线性对话图谱与超长会话线性视图双管理

## 适用场景

- 对接多家模型 API 并深度调试最终发送的 Prompt 与 Token 分布
- 导入 SillyTavern 角色卡与世界书继续编辑运行
- 让 Agent 在授权范围内调用本地 OCR、Git、媒体生成等工具
- 本地生成图像/音频/视频并集中管理资产

## 场景标签

`AI 助手` `RAG` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L6:  本地优先的 AI 能力枢纽 | 人类工作台与 Agent 运行时
> L40: - **Agent 运行时**：Agent 可调用已注册并启用的方法。系统负责校验参数、按策略请求审批、管理执行任务，并将结果返回对话。
> L78: - **广泛适配**: 原生支持 OpenAI, Anthropic, Gemini, xAI (Grok), SiliconFlow, DeepSeek, Vertex AI 等，兼容 Ollama 等本地模型。

## 星数曲线

```mermaid
xychart-beta
    title "miaotouy/aio-hub 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 143 --> 148
    line [144, 145, 146, 147, 146, 146]
```

2026-11-25 144 → 2026-12-24 146（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6628efe46efe` · [字段定义](../../DATASET.md)*
