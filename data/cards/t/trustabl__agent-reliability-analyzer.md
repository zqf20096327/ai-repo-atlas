# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**给 AI agent 代码做可靠性静态扫描并自动修复的开发者工具**

Trustabl 开源的命令行扫描器，用确定性静态分析（不联网、不用 LLM）检查 agent 仓库中的可靠性缺陷：模糊的工具描述、缺失重试与超时、未类型化参数、缺失护栏、过大的工具授权等，并通过 trustabl enrich --apply 将修复直接写入源码。覆盖 9 个 SDK（Claude Agent SDK、OpenAI Agents SDK、Google ADK、MCP、LangChain/LangGraph 等）、7 种语言、6 个检测范围；规则从独立 git 仓库动态解析并本地缓存。可经 brew/scoop/docker 安装，也能作为 stdio MCP server、npm/PyPI 包或在 CI 流水线中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性静态分析：完全本地运行，无需账号、代码上传或 LLM
- 每个 finding 附带修复，trustabl enrich --apply 直接写回源码
- 覆盖 490+ 规则、9 SDK、7 语言、6 个检测范围（tool/agent/subagent/skill/slash_command/repo）
- 检测规则从独立 git 仓库动态解析，规则更新与二进制发布解耦

## 适用场景

- 在 CI 中用退出码拦截未达可靠性阈值的 agent 代码合并
- 上线前检查 agent 的工具授权、护栏与超时/重试配置是否缺失
- 在编辑器或 MCP 客户端里实时查看 agent 代码的可靠性问题

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L117: CI-friendly exit codes · also runs as a local stdio MCP server (`trustabl mcp`).
> L125: Scanning needs no key and no network. Applying fixes uses your own Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-24"]
    y-axis "stars" 89 --> 96
    line [90, 95, 94, 94]
```

2026-11-25 90 → 2026-12-24 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c6040933fd93` · [字段定义](../../DATASET.md)*
