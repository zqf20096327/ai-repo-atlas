# langchain-ai/langsmith-cli

⭐ 82 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/langsmith-cli) · 组织维护

**面向编码 Agent 的 LangSmith 资源查询管理 CLI**

为 AI 编码代理与开发者提供对 LangSmith 的可脚本化访问：查询与管理项目、trace、run、数据集、评估器、实验与线程。安装覆盖安装脚本、Homebrew、Scoop、PyPI 与 GitHub Releases，支持 self-update 与多 profile 认证（OAuth/API key/OS 钥匙串）。内置 LLM Gateway 代理命令（实验性）可将 Anthropic/OpenAI 请求经网关转发，`langsmith setup` 可为编码代理配置技能与 MCP server，并生成面向代理的任务式命令参考文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent-first 设计：为 Claude Code/Cursor 等编码代理提供技能与 MCP server 一键配置
- 多 profile 认证：OAuth、API key、OS keychain 存储与环境变量间接引用
- LLM Gateway wrap 代理：为命令运行注入凭据并指向网关端点
- 结构化输出：JSON 默认（管道场景）、--jq 内置过滤、细粒度退出码规范

## 适用场景

- 让编码代理直接查询 trace/实验结果并管理 LangSmith 资源
- 在 CI 或脚本中以 JSON 输出与退出码自动化 LangSmith 工作流
- 通过网关代理统一管理本地 agent 的 Anthropic/OpenAI 凭据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent-first CLI for querying and managing LangSmith resources.
> L5: Built for AI coding agents (deepagents, Claude Code, Cursor, etc.) and developers who need fast, scriptable access t
> L186: # Give your coding agents (Claude Code, Cursor, Codex) the LangSmith skills and MCP server

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-cli 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-11-25 81 → 2026-12-24 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4ee6c4e4cf30` · [字段定义](../../DATASET.md)*
