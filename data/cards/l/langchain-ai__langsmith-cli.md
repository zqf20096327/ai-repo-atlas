# langchain-ai/langsmith-cli

⭐ 82 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/langsmith-cli) · 组织维护

**面向编码 agent 的 LangSmith 资源查询与管理 CLI**

为 AI 编码 agent（Claude Code、Cursor、Codex 等）和开发者提供对 LangSmith 资源的命令行访问：项目、traces、runs、数据集、评估器、实验与线程均可通过脚本化命令查询和管理。支持多渠道安装（安装脚本、Homebrew、Scoop、PyPI、GitHub Releases）与 self-update；认证支持 API key、OAuth、多 profile 与 OS keychain 存储。提供实验性的 LLM Gateway（代理 Anthropic/OpenAI 请求）与 Tool Gateway（调用 MCP 工具，含 Linear、Slack、GitHub 集成）；输出支持 JSON 与 --jq 过滤，并为 agent 生成任务导向的命令参考文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向编码 agent：langsmith setup 一键配置技能与 MCP server
- LLM Gateway 代理 Anthropic/OpenAI 请求并自动附加凭据
- Tool Gateway 列出与调用工作区 MCP 工具，无需 MCP 客户端
- 输出支持 JSON/--jq，管道输出默认 JSON（1.0.0 起）

## 适用场景

- 让编码 agent 查询与 LangSmith 中的 traces、数据集、实验交互
- 脚本化管理 LangSmith 项目与评估流程
- 通过 gateway 代理为本地 agent 命令统一注入 API 凭据
- 从命令行调用工作区已配置的 MCP 工具（如建 Linear issue）

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent-first CLI for querying and managing LangSmith resources.
> L5: Built for AI coding agents (deepagents, Claude Code, Cursor, etc.) and developers who need fast, scriptable access t
> L224: # Give your coding agents (Claude Code, Cursor, Codex) the LangSmith skills and MCP server

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-cli 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-11-27 81 → 2026-12-26 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8cebb550837f` · [字段定义](../../DATASET.md)*
