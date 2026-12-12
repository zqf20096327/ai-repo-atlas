# Mintplex-Labs/anything-llm

⭐ 69,089 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Mintplex-Labs/anything-llm) · [官网](https://anythingllm.com) · 组织维护

**本地优先的多用户私有 AI 聊天与 Agent 应用**

 AnythingLLM 是一个 all-in-one AI 应用：接入本地或云端 LLM，导入文档后即可进行带来源引用的对话，内置 Agent 能力（浏览网页、定时任务、无代码 Agent 构建）、MCP 兼容、多用户权限管理（Docker 版）以及内嵌网站聊天组件。内置本地 LLM 引擎（基于 Lemonade 与 llama.cpp，支持 NVIDIA/AMD/Intel），默认使用 LanceDB 向量库，也可选择多种外部向量库。提供桌面安装包、Docker 自托管及多家云平台部署模板，另有开发者 API。含匿名遥测，可通过环境变量或在应用内关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 17,264 位贡献者
- 涨星:近 1 天 **+66**(自 20261016 起算)
- 平台:WINDOWS / LINUX / ANDROID · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 内置本地 LLM 引擎，CPU/GPU（CUDA/Vulkan）运行本地模型，由 Lemonade 与 llama.cpp 驱动
- 支持 40 余种 LLM 提供商、多种嵌入模型与向量数据库（默认 LanceDB）
- AI Agent 能力：无代码构建、MCP 兼容、定时任务、工作区内浏览网页等工具
- 多用户与自定义角色权限（Docker 版），可嵌入网站的聊天组件与开发者 API

## 适用场景

- 在本地或私有环境搭建基于自有文档的知识问答
- 团队多用户共享一个带权限控制的 LLM 实例
- 用 AI Agent 自动化执行定时任务和工作流
- 在网站上嵌入客服/问答聊天组件

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L38: AnythingLLM is the all-in-one AI application that lets you build a private, fully-featured ChatGPT—without compromi
> L44: - Built-in local LLM engine - Run local models on your CPU or GPU (NVIDIA via CUDA, AMD and Intel via Vulkan) with 
> L61: - Works with all popular closed and open-source LLM providers.

## 星数曲线

```mermaid
xychart-beta
    title "Mintplex-Labs/anything-llm 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 68163 --> 69173
    line [68247, 68282, 68307, 68344, 68380, 68403, 68440, 68470, 68484, 68517, 68565, 68641, 68672, 68705, 68727, 68758, 68807, 68856, 68883, 68917, 68939, 68965, 68991, 69051, 69089]
```

2026-11-13 68,247 → 2026-12-12 69,089（+842）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `63eaacfa2923` · [字段定义](../../DATASET.md)*
