# sterlp/eclipse-peon-ai

⭐ 34 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sterlp/eclipse-peon-ai) · [官网](https://peon-ai-4e.sterl.org/) · 个人维护

**Eclipse IDE 内置 LLM 助手插件，支持离线本地模型**

以 Eclipse 插件形式安装的 LLM 助手，集成进工作台为开发者提供聊天、语音对话与工作区操作能力。工具层覆盖文件读写、查找替换、构建项目、运行 JUnit 测试、经 JDT 查找类型引用及只读诊断 shell；支持 MCP 服务器（HTTP/STDIO、OAuth2 登录）、可自指向的 Web 搜索（DuckDuckGo 或自建 SearXNG）、会话压缩与跨会话记忆。构建测试目标为 Eclipse 2026-09，需要 Java 21，提供更新站点、Marketplace 与源码构建三种获取途径。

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

- 聊天/语音对话，感知活动工作区、编辑器与选区上下文
- 工作区工具：读写文件、grep、构建、运行 JUnit、JDT 代码查询
- 支持 Ollama、LM Studio、llama.cpp 等本地后端及多家云端提供方
- 自定义 agents、slash 命令与 skills（遵循 agentskills.io 规范）

## 适用场景

- 在 Eclipse 中让 AI 读写代码、跑测试并汇报错误
- 用本地 llama.cpp/Ollama 模型离线进行代码助手对话
- 通过 MCP 服务器扩展工具并保持 token 在内存中

## 场景标签

`AI 助手` `编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: A lightweight, context-aware LLM assistant that integrates directly into your Eclipse workbench to support developer
> L34: - **Any provider, local or hosted** — Ollama, LM Studio, OpenAI and OpenAI-compatible, Azure Foundry, GitHub Copilo
> L133: - Java 21

## 星数曲线

```mermaid
xychart-beta
    title "sterlp/eclipse-peon-ai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-03 33 → 2027-01-01 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8412f5ff07bf` · [字段定义](../../DATASET.md)*
