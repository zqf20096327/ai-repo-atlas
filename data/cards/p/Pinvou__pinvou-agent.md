# Pinvou/pinvou-agent

⭐ 3,046 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Pinvou/pinvou-agent) · [官网](https://pinvou.com/) · 组织维护 · 中文 README

**开源桌面 AI agent 工作台，产出文件等实际交付物**

基于 Tauri 2 + React + Rust 的桌面 AI agent 应用，含三种工作方式：任务执行（结合附件、本地知识库、MCP 工具生成可复用文件）、设计（自然语言生成可编辑海报/可视化）、编码（经 ACP 接入 Codex/Claude Code/Kimi 操作真实项目）。提供本地知识库与向量检索、记忆中心、人格卡、技能与工作流、统一工具商店、OAuth 连接器。模型侧支持本地 vLLM 与任意 OpenAI 兼容 API。从源码运行需 Node.js、npm、Rust 工具链及 Tauri 2 系统依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种模式：任务交付、可视化设计、经 ACP 接入编码 agent
- 本地知识库（全文+向量检索）与带确认机制的记忆中心
- 统一工具商店：本地/远程 MCP、CLI 工具、API 连接器
- 支持本地 vLLM 与任意 OpenAI 兼容端点，多配置按会话切换

## 适用场景

- 让 agent 结合个人知识库完成调研、分析、写作并交付文件
- 自然语言生成海报与数据可视化并继续编辑
- 在桌面工作区中用 Codex/Claude Code 操作真实代码项目
- 本地模型+本地工具实现完全本地的隐私执行循环

## 场景标签

`AI 助手` `编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L23: Pinvou Agent is more than a chat window. It brings everyday work, visual design, and software development into one 
> L39: Use **Codex, Claude Code, or Kimi** through ACP in the same desktop workspace. The coding agent can read and edit a
> L95: Pinvou Agent works with **local vLLM** and any **OpenAI-compatible API**. Save multiple model configurations in the

## 星数曲线

```mermaid
xychart-beta
    title "Pinvou/pinvou-agent 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2570 --> 3092
    line [2613, 2916, 2958, 2978, 2994, 3011, 3020, 3032, 3041, 3042, 3044, 3043, 3044, 3045, 3046, 3045, 3047, 3048, 3049, 3048, 3047, 3046, 3046]
```

2026-11-07 2,613 → 2026-12-07 3,046（+433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `022edc2ae73b` · [字段定义](../../DATASET.md)*
