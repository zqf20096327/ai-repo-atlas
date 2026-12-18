# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**面向 AI Agent 代码的本地可靠性扫描器：检出并修复失败隐患**

Trustabl 出品的确定性静态分析扫描器，在代码进入生产前检出 Agent 可靠性缺陷：工具描述模糊、缺少重试与超时、参数未标注类型、缺护栏、工具权限超出声明等，并可直接将修复写入源码。覆盖 9 个 SDK、7 种语言、6 个检测范围（tool/agent/subagent/skill/slash_command/repo），以 Agent 而非仓库为分析单元。扫描完全本地运行、无需网络与 LLM；应用修复需自备 Anthropic/OpenAI/Google 密钥；规则从独立 git 仓库拉取并本地缓存。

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

- 确定性静态分析，扫描无需 LLM、无需网络、代码不上传
- 每个发现附带修复，trustabl enrich --apply 可直接写入源码
- 覆盖 9 个 SDK（Claude Agent SDK、OpenAI Agents SDK、Google ADK、MCP 等）与 6 个检测范围
- 退出码作 CI 门禁，输出 human/JSON/SARIF 2.1.0

## 适用场景

- Agent 项目上线前扫描工具权限、超时与护栏缺口
- 在 CI 流水线中按严重度门禁拦截有问题的 Agent 代码
- 审计 Claude Code 子代理与 SKILL.md 的工具授权配置

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L22: Deterministic static analysis for agent code, across nine SDKs and seven languages.
> L101: CI-friendly exit codes · also runs as a local stdio MCP server (`trustabl mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-18"]
    y-axis "stars" 87 --> 96
    line [88, 89, 90, 95, 94, 94]
```

2026-11-19 88 → 2026-12-18 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0092fb5f1054` · [字段定义](../../DATASET.md)*
