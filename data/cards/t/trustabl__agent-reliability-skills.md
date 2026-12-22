# trustabl/agent-reliability-skills

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/trustabl/agent-reliability-skills) · 组织维护

**为 agent 仓库生成编码前可靠性技能的 MCP 服务器**

Trustabl Forge 的 MCP 服务器：读取仓库依赖清单（package.json、pyproject.toml、requirements.txt、go.mod 等），识别其中使用的 agent SDK，按 Trustabl 检测规则生成针对该仓库的 SKILL.md 编码前可靠性技能；agent 在写代码时读取该技能并遵循规则，而非事后扫描才发现问题。技能按仓库生成并随依赖与规则更新重新生成；通过 Claude Code 插件、MCP 客户端（Cursor、Claude Desktop）、CLI 及 GitHub Actions 多种方式运行，首次调用后基于缓存可离线工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按仓库依赖清单自动检测所用 agent SDK 并生成对应 SKILL.md
- 支持 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain/LangGraph、CrewAI、Pydantic AI、Vercel AI SDK、AutoGen 等
- 提供 MCP 服务器、CLI（trustabl forge）与 GitHub Actions 集成，同一技能多端生成
- 写入文件仅在 output_path 指定且为自身生成时替换，不覆盖手写文件

## 适用场景

- 为使用 agent 框架的仓库生成编码前的可靠性规则技能
- 在 CI 中每次 push 后保持技能与依赖、规则同步更新
- 通过 Cursor 或 Claude Desktop 等客户端为任意本地仓库生成技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Reliability Skills is the MCP server for Trustabl Forge. It writes a pre-coding reliability skill for **your**
> L8: exactly those SDKs. An agent that reads the skill applies the rules while it writes code, instead of meeting them
> L14: Supported SDKs include the Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain and LangGraph, CrewAI,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-skills 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-22"]
    y-axis "stars" 61 --> 70
    line [62, 68, 67, 68, 69, 69]
```

2026-11-23 62 → 2026-12-22 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `eb1c5f71a070` · [字段定义](../../DATASET.md)*
