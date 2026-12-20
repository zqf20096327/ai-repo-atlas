# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**AI agent 代码可靠性扫描器：生产前发现并修复 agent 缺陷**

Trustabl 出品的开源确定性静态分析工具，扫描 agent 仓库中导致生产故障的可靠性缺口：模糊的工具描述、缺失重试/超时、未类型化参数、无护栏、超授权工具授予等，并通过 trustabl enrich --apply 将修复直接写入源码。覆盖 470+ 规则、9 个 SDK、7 种语言、6 个检测范围（tool/agent/subagent/skill/slash_command/repo），按 SDK 与语言分别限定规则。扫描全程本地运行、无需网络与密钥；应用修复需自备 Anthropic/OpenAI/Google key。规则不内嵌于二进制，从独立 git 仓库拉取并缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性静态分析：无云扫描、无账号、无代码上传、无 LLM 参与扫描
- 每个发现附带修复，trustabl enrich --apply 直接写回源码
- 9 SDK × 7 语言，规则按 SDK 与语言分别限定，不跨 SDK 通用
- CI 退出码门控：达到 medium 级别退出 1，可阻断流水线

## 适用场景

- 上线前扫描 agent 仓库，拦截无护栏 shell 工具、无超时 HTTP 调用等缺陷
- 在 CI 流水线中以严重度阈值门控 agent 代码合入
- 审计 Claude Code 的 subagent/skill/slash command 的工具授权是否过宽
- 在 VS Code/Cursor 等编辑器中以 MCP 服务器形式边写边查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L90: **Scanning runs entirely on your machine.** No cloud scanner, no account, no
> L101: CI-friendly exit codes · also runs as a local stdio MCP server (`trustabl mcp`).

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-20"]
    y-axis "stars" 88 --> 96
    line [89, 90, 95, 94, 94]
```

2026-11-21 89 → 2026-12-20 94（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `73030d841d3b` · [字段定义](../../DATASET.md)*
