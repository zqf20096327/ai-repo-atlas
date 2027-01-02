# sterlp/eclipse-peon-ai

⭐ 34 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sterlp/eclipse-peon-ai) · [官网](https://peon-ai-4e.sterl.org/) · 个人维护

**面向 Eclipse 用户的离线优先 LLM 编程助手插件**

以 Eclipse 插件形式集成到工作台的 LLM 助手：提供聊天界面、多标签会话、语音对话、工作区读写/搜索/构建/测试工具、活动编辑器上下文感知、上下文压缩、codegraph 知识图谱接入、MCP 服务器（HTTP/STDIO/OAuth2）、可自定 web 搜索（DuckDuckGo/SearXNG）与跨会话记忆，并支持自定义 agent、斜杠命令与技能（遵循 agentskills.io 规范）。基于 LangChain4j 构建，重点支持 llama.cpp 等本地 LLM；需 Java 21 与 Eclipse 2026-09，通过更新站点或 Marketplace 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区工具：读写文件、grep、构建项目、运行 JUnit 并报告堆栈
- 多 Provider：Ollama/LM Studio/llama.cpp 本地，OpenAI/Claude/Gemini 等云端
- MCP 支持（HTTP/STDIO/OAuth2 登录）与自定义 agent/命令/技能
- 上下文压缩与 codegraph 知识图谱单次调用检索

## 适用场景

- 在 Eclipse 中离线使用本地 LLM 辅助日常开发
- 让 AI 读取工作区上下文并代为执行构建/测试/编辑
- 通过自定义 agent 和技能固化团队工作流

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: A lightweight, context-aware LLM assistant that integrates directly into your Eclipse workbench to support developer
> L36: - **Any provider, local or hosted** — Ollama, LM Studio, OpenAI and OpenAI-compatible, Azure Foundry, GitHub Copilo
> L233: - LangChain4j - Java LLM framework

## 星数曲线

```mermaid
xychart-beta
    title "sterlp/eclipse-peon-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-04 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `057e62885c8d` · [字段定义](../../DATASET.md)*
