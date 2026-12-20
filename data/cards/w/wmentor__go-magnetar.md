# wmentor/go-magnetar

⭐ 32 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制终端 AI 开发环境：对话、RAG 知识库与多智能体**

以 Go 编写的终端 AI Agent 环境，将聊天、Shell 执行、RAG 知识库、可定制技能文件与多智能体编排打包为单个独立二进制，无外部依赖。内置嵌入向量库（chromem）与 15+ 格式的纯 Go 文档解析器，可对文档和网页建立本地索引并基于内容回答；通过 YAML 配置连接任意 OpenAI 兼容 API；支持双向 MCP（可作服务端或客户端），集成 Confluence、JIRA、GitHub、GitLab（默认关闭）；提供声明式 Flow 引擎编排多步工作流。Windows 需经 WSL 或 Cygwin 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件二进制分发，零依赖本地 RAG（内置 chromem 向量库与纯 Go 解析器）
- 双向 MCP：可作 MCP 服务端暴露工具，也可作客户端接入外部 MCP 服务
- 子智能体与声明式 Flow 引擎编排多步任务（YAML 定义、进度跟踪、卡死检测）
- 自动掩码密钥并剥离环境变量（TOKEN/KEY/SECRET）

## 适用场景

- 在终端中让 Agent 审查 PR、分析代码质量
- 索引项目文档后基于自有内容提问（可全程离线）
- 抓取并分析 JIRA 问题、编辑 Confluence 页面
- 通过 YAML Flow 编排研究→实现→审查的多步开发流程

## 场景标签

`AI 助手` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L9: - **Zero-dependency local RAG:** Embedded vector store (`chromem`) and pure-Go parsers for 15+ formats (`.pdf`, `.do

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 30, 31, 32, 32]
```

2026-11-21 29 → 2026-12-20 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6a2f3f0d7ec5` · [字段定义](../../DATASET.md)*
