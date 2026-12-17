# langchain-ai/langsmith-cli

⭐ 82 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/langchain-ai/langsmith-cli) · 组织维护

**面向编码 agent 的 LangSmith 资源查询管理 CLI**

提供命令行方式查询和管理 LangSmith 的项目、追踪、运行、数据集、评估器、实验与线程，面向 AI 编码 agent（Claude Code、Cursor 等）和需要脚本化访问的开发者。关键机制包括：多渠道安装（安装脚本/Homebrew/Scoop/PyPI/GitHub Releases）、多 profile 认证与 OS 钥匙串存密、JSON/jq 输出与详细退出码便于脚本判断、`langsmith setup` 一键为编码 agent 配置技能与 MCP server、gateway wrap 可将命令的 Anthropic/OpenAI 请求经本地代理接入 LangSmith LLM Gateway。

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

- 为编码 agent 提供任务导向命令参考（langsmith docs agents）与 setup 一键配置
- 多 profile 认证，支持环境变量引用、命令读取与 macOS/Windows/Linux 钥匙串存密
- 全部命令支持 --json/--jq 过滤输出，并提供带语义的退出码便于脚本与 agent 处理
- gateway wrap 启动本地代理，将命令的 Anthropic/OpenAI 请求接入 LangSmith LLM Gateway

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 直接查询追踪、数据集与实验结果
- 脚本化批量导出 trace 与运行数据为 JSON
- 在自托管 LangSmith 部署中生成恢复管理员密码哈希
- 通过统一网关凭证运行多个编码 agent

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agent-first CLI for querying and managing LangSmith resources.
> L5: Built for AI coding agents (deepagents, Claude Code, Cursor, etc.) and developers who need fast, scriptable access t
> L186: # Give your coding agents (Claude Code, Cursor, Codex) the LangSmith skills and MCP server

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-cli 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-09", "2026-12-17"]
    y-axis "stars" 80 --> 83
    line [81, 82, 82]
```

2026-11-18 81 → 2026-12-17 82（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c1466f87e300` · [字段定义](../../DATASET.md)*
