# Pinvou/pinvou-agent

⭐ 2,944 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Pinvou/pinvou-agent) · [官网](https://pinvou.com/) · 组织维护 · 中文 README

**给个人用户的桌面 AI agent 工作区，产出文件而非聊天**

基于 Tauri 2 + React 的开源桌面应用，将日常工作、视觉设计与编码整合进一个工作区：多会话管理、附件解析、本地知识库（全文+向量检索）、记忆中心、角色卡、MCP/CLI 工具商店与工作流；设计模式下由提示词生成海报/可视化并可直接编辑元素；通过 ACP 接入 Codex、Claude Code、Kimi 等编码 agent。可搭配本地 vLLM 或任意 OpenAI 兼容端点。需从源码构建运行，数据本地化程度取决于所启用的模型与工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类模式：Work 任务交付、Design 可编辑视觉产出、Code 通过 ACP 接入真实项目
- 本地知识库（全文+向量检索）、记忆中心与 Persona 角色卡池
- 统一工具商店：本地/远程 MCP 服务器、CLI 工具与 API 连接器（飞书、钉钉、企业微信等）
- 支持本地 vLLM 与任意 OpenAI 兼容 API，可完全本地化运行

## 适用场景

- 让 agent 完成研究、分析、写作并交付可复用文件
- 用自然语言生成海报和数据可视化并继续调整设计
- 在桌面工作区中让编码 agent 读写真实项目
- 搭建带知识库检索的个人私有 AI 工作环境

## 场景标签

`AI 助手` `编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L23: Pinvou Agent is more than a chat window. It brings everyday work, visual design, and software development into one 
> L31: Combine attachments, personal knowledge, specialist personas, Skills, MCP tools, and workflows to research, analyze
> L95: Pinvou Agent works with **local vLLM** and any **OpenAI-compatible API**. Save multiple model configurations in the

## 星数曲线

```mermaid
xychart-beta
    title "Pinvou/pinvou-agent 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2929 --> 3064
    line [3044, 3045, 3046, 3045, 3047, 3048, 3049, 3048, 3047, 3046, 3049, 3050, 3051, 3052, 3053, 2981, 2982, 2984, 2940, 2941, 2943, 2944]
```

2026-11-24 3,044 → 2026-12-23 2,944（-100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ffea5d36e906` · [字段定义](../../DATASET.md)*
