# wmentor/go-magnetar

⭐ 32 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制终端 AI 代理环境：内置 RAG 与多代理工作流**

以 Go 编写的终端 AI 开发环境，单个独立二进制内置向量库（chromem）与 15+ 文档格式解析器，无需 Python/Node/Docker。提供 TUI 对话、直接执行 shell 命令、/index 建立本地知识库、可复用技能文件、子代理与 YAML 声明式流程引擎，支持作为 MCP server/client 双向接入，可集成 Confluence、JIRA、GitHub、GitLab 并发送通知。Windows 需 WSL/Cygwin 运行。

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

- 单二进制零依赖：内嵌向量库与纯 Go 解析器，可搭配 Ollama 实现全离线运行
- 双向 MCP：既可作为客户端连接外部 MCP 服务器，也可作为 server 暴露本地知识库
- YAML 声明式流程引擎：阶段执行、动态子任务、卡死检测与人工审批环节
- 自动脱敏：对 TOKEN/KEY/SECRET 类变量做 secret masking 与 env stripping

## 适用场景

- 在终端对 PR 或代码库发起代码审查
- 将本地文档索引进知识库后做基于自身内容的问答
- 接 JIRA/Confluence 自动汇总工单并编辑页面
- 敏感数据环境下用 Ollama 做全本地分析

## 场景标签

`工作流自动化` `代码审查` `AI 助手` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L7: Most terminal AI agents are either thin API wrappers or require Python, Node.js, and Docker containers just to index
> L18: - **Index** — `/index <file|url>` adds documents to your RAG knowledge base; documents become immediately available

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-27"]
    y-axis "stars" 29 --> 33
    line [31, 30, 31, 32, 32]
```

2026-11-28 31 → 2026-12-27 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e7cf5bb49107` · [字段定义](../../DATASET.md)*
