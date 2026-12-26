# 2722039978-source/Noosphere

⭐ 54 · Go · 推送 2026-12-13 · [GitHub](https://github.com/2722039978-source/Noosphere) · [官网](https://github.com/2722039978-source/Noosphere/releases/latest) · 个人维护 · 中文 README

**本地优先的 Windows AI 项目工作台，集成对话、任务与项目记忆**

面向 Windows/Linux 桌面的本地优先 AI 项目工作台：每个项目目录绑定独立的对话、任务、记忆和资料。核心机制包括：本地 GGUF 模型导入与 llama-server/内置运行时启动验证、云端 API（DeepSeek/OpenAI/Claude/Gemini）接入与切换、附件建立索引并在回答中保留文件名/页码/行号出处、任务审批时间线与工作副本内授权的 Agent 执行、项目约定记忆的保存与编辑。附件每消息 3 份、总量上限 2 GiB；Agent 工作区隔离依赖 Windows AppContainer 或 Linux bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GGUF 模型导入、运行时安装与连接检查试聊
- 回答附引文，检查器定位到附件源码行与页码
- 任务审批制 Agent：工作副本修改、退出码与统一差异审阅
- 项目记忆保存来源可查看、编辑、暂停或删除

## 适用场景

- 接手陌生代码库时对话定位启动入口与配置加载位置
- 同时拖入多版需求文档让模型逐条标出变更出处
- 在有目录授权的工作区里让 Agent 修改并验证代码
- 为项目沉淀构建命令等长期约定供后续会话使用

## 场景标签

`RAG` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Noosphere 是本地优先的 AI 项目工作台。每个项目有自己的对话、任务、记忆和资料。重新打开目录后，可以沿着原来的会话和任务继续工作。
> L83: 本地模型可使用已安装的 Ollama、LM Studio 或受支持的便携 llama.cpp 环境。安装包提供桌面程序和内置服务，模型权重通过对应引擎获取。云端对话可接入 DeepSeek、OpenAI、Claude、Gemini

## 星数曲线

```mermaid
xychart-beta
    title "2722039978-source/Noosphere 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-27 53 → 2026-12-26 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `542bdb7d6f34` · [字段定义](../../DATASET.md)*
