# trustabl/agent-reliability-skills

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/trustabl/agent-reliability-skills) · 组织维护

**为仓库生成编程前可靠性技能的 MCP 服务器，供 Claude 类编码 agent 使用**

Trustabl Forge 的 MCP 服务器：读取仓库的依赖清单（package.json、pyproject.toml、requirements.txt、go.mod 等），识别其使用的 agent SDK，并按 Trustabl 检测规则为这些 SDK 生成对应的 SKILL.md 预编码技能；编码 agent 读取该技能后在写代码时即应用规则，而非事后在扫描中发现问题。技能按仓库生成并随依赖与规则更新。提供 Claude Code 插件、MCP 服务器、CLI、PyPI、GitHub Actions 等多种接入方式；首次调用需联网下载分析器与规则库，之后可离线运行。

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

- 按仓库依赖清单自动检测 agent SDK 并生成对应 SKILL.md
- 同一技能可经 Claude Code 插件、MCP、CLI、PyPI、GitHub Actions 等九种入口生成
- 写入文件仅限 output_path 指定路径且不覆盖手写文件
- 首次调用后分析器与规则库本地缓存，可离线工作，下载经 checksums.txt 校验

## 适用场景

- 为使用 LangChain/OpenAI Agents SDK 等框架的 agent 仓库生成预编码可靠性技能
- 通过 Claude Code 插件让 agent 在写代码前先获取本项目规则
- 用 GitHub Actions 在每次推送时保持技能最新

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Reliability Skills is the MCP server for Trustabl Forge. It writes a pre-coding reliability skill for **your**
> L8: exactly those SDKs. An agent that reads the skill applies the rules while it writes code, instead of meeting them
> L14: Supported SDKs include the Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain and LangGraph, CrewAI,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-skills 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 61 --> 70
    line [62, 68, 67, 68, 69, 69]
```

2026-11-21 62 → 2026-12-12 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `927fb638293f` · [字段定义](../../DATASET.md)*
