# langchain-ai/langsmith-cli

⭐ 82 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/langchain-ai/langsmith-cli) · 组织维护

**面向编程 Agent 的 LangSmith 资源查询与管理 CLI**

用于查询和管理 LangSmith 资源（项目、trace、运行、数据集、评估器、实验、线程）的命令行工具，设计目标用户是 AI 编程 Agent 与需要脚本化访问的开发者。提供安装脚本、Homebrew、Scoop、PyPI、GitHub Releases 多种安装方式，支持多 profile 凭据管理（API key 环境变量、OAuth、OS keychain）。内置实验性 LLM Gateway 命令可代理 Anthropic/OpenAI 请求，`langsmith setup` 可为编程 Agent 配置技能与 MCP server，输出支持 JSON 与 --jq 过滤，并定义了供脚本使用的退出码体系。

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

- 为编程 Agent（Claude Code/Cursor/Codex 等）提供技能与 MCP server 一键配置（langsmith setup）
- gateway wrap 在本地启动代理，将 Anthropic/OpenAI 请求经 LLM Gateway 转发并注入凭据
- 面向任务的 Agent 参考文档（docs/agent-reference.md），可由 langsmith docs agents 生成
- 管道输出默认 JSON，内置 --jq 过滤，无需单独安装 jq

## 适用场景

- 让编程 Agent 查询 trace、数据集与实验结果
- 脚本化批量管理 LangSmith 项目与评估流程
- 通过 LLM Gateway 统一管理 Agent 的 Anthropic/OpenAI 凭据
- 自托管部署生成恢复管理员密码哈希

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent-first CLI for querying and managing LangSmith resources.
> L5: Built for AI coding agents (deepagents, Claude Code, Cursor, etc.) and developers who need fast, scriptable access t

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-cli 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-09", "2026-12-10"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-11-11 81 → 2026-12-10 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bbf9202e99b6` · [字段定义](../../DATASET.md)*
