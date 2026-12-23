# wmentor/go-magnetar

⭐ 32 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wmentor/go-magnetar) · 个人维护

**单二进制 Go 终端 AI 开发环境：RAG 知识库+多 Agent+MCP**

以单个自包含 Go 二进制分发的终端 AI 开发环境，内置本地向量库（chromem）与 15+ 格式纯 Go 解析器实现零依赖 RAG，无需 Python/Node/Docker。提供 TUI 交互、直接 shell 执行、YAML 声明式 Flow 工作流、可复用 Skill 文件、双向 MCP（客户端与服务器），以及 Confluence/JIRA/GitHub/GitLab 集成（默认关闭）。通过环境变量或 config.yml 配置任意 OpenAI 兼容 API key；Windows 需 WSL 或 Cygwin 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖本地 RAG：内嵌 chromem 向量库与 15+ 格式纯 Go 解析器
- 双向 MCP：可作服务器暴露工具，也可作客户端接入外部 MCP
- YAML 声明式 Flow 引擎：阶段执行、动态子任务、人工审批节点
- 内置 Confluence/JIRA/GitHub/GitLab/SSH/CVE 工具与密钥自动掩码

## 适用场景

- 在终端里对话式审查 PR、分析代码质量
- 索引项目文档并用本地知识库问答
- 配合 Ollama 做完全离线的敏感文档分析
- 编排多 Agent 开发工作流（研究→实现→审查）

## 场景标签

`多智能体` `工作流自动化` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI-powered development environment with an integrated knowledge base, customizable skills, and a multi-agent arch
> L7: Most terminal AI agents are either thin API wrappers or require Python, Node.js, and Docker containers just to index

## 星数曲线

```mermaid
xychart-beta
    title "wmentor/go-magnetar 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-23"]
    y-axis "stars" 29 --> 33
    line [30, 31, 30, 31, 32, 32]
```

2026-11-24 30 → 2026-12-23 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `d32d0f39b485` · [字段定义](../../DATASET.md)*
