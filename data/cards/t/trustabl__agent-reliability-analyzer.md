# trustabl/agent-reliability-analyzer

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/trustabl/agent-reliability-analyzer) · [官网](https://www.trustabl.ai/products/) · 组织维护

**给 AI agent 开发者的代码可靠性静态扫描与修复 CLI**

本地运行的确定性静态分析工具，扫描 agent 仓库中的可靠性缺口：工具描述模糊、缺失重试与超时处理、参数未标注类型、缺少 guardrails、工具权限超出声明等，并可通过 enrich --apply 直接向源码写入修复。覆盖 9 个 SDK、7 种语言、460+ 规则，规则从独立 git 仓库拉取并与二进制解耦。扫描无需密钥与网络；应用修复需使用用户自己的模型密钥。支持 CLI、MCP server、编辑器扩展与 CI 流水线接入，输出 human/JSON/SARIF。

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

- 对 tool/agent/subagent/skill/slash_command/repo 六个作用域分别扫描与打分
- 每条 finding 附带修复，trustabl enrich --apply 可写入源码
- 退出码作为 CI 门禁：达到 medium 严重度返回 1 使流水线失败
- 规则存于独立 git 仓库，可与二进制发布解耦更新

## 适用场景

- 上线前扫描 agent 仓库定位超时、无重试、权限过大等问题
- 在 CI 中按严重度门禁拦截不达标的 agent 构建
- 审计 Claude Code 子代理与 skill 的工具授权是否越界
- 在编辑器内边写 agent 代码边获取可靠性发现

## 场景标签

 · 领域:AI agent 开发工具/代码质量

## 证据(README 行号)

> L18: **Agent Reliability Analyzer** is Trustabl's open-source, deterministic scanner that finds and fixes agent reliabil
> L21: It runs entirely on your machine: no cloud scanner, no account, no code upload, no LLM.
> L98: 9 SDKs · 7 languages · human, JSON, or SARIF 2.1.0 output ·

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-analyzer 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 78 --> 96
    line [79, 87, 88, 89, 90, 95, 94, 94]
```

2026-11-07 79 → 2026-12-07 94（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f37c40793957` · [字段定义](../../DATASET.md)*
