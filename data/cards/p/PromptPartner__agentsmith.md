# PromptPartner/agentsmith

⭐ 146 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护 · 中文 README

**给 AI agent 交付工作加验证与凭证的 harness 工具**

开源 agent harness，口号为 Proof before done：为交给 AI agent 的代码、数据、文档、研究、营销、运维、安全等工作定义 work profile，约定“完成”的含义。核心机制包括 `agentsmith verify` 按 `.harness/verify.conf` 运行项目检查并写回执、无人值守的 maker/checker 沙箱运行（无网络、预算与尝试上限）、预置约 100 行 lean 规则与面向小/本地模型的 `--tier guided` 全量规则，并用固定判据的对照评测度量规则的实际影响。提供 macOS/Windows/Linux 独立构建（内置运行时，无需 Python），或通过 Claude Code/Codex 等 agent 按官方安装指南安装；另有源码构建路径供贡献者使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- `agentsmith verify` 运行项目检查并生成结果回执
- 无人值守 maker/checker 运行：沙箱、无网络、预算与尝试上限
- lean/guided 双档规则，附带固定判据的对照评测结果
- 9 种 work profile 定义各工作的验收凭据

## 适用场景

- 让 coding agent 交付前必须通过项目自有检查并留下凭证
- 限定范围与预算地运行无人值守 agent 任务
- 为团队仓库安装可协作评审的 agent 规则与验证脚手架
- 在安装前审计 skill/插件/MCP 配置的安全性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Your agent can do the work. AgentSmith makes it prove the result. It runs your project's own
> L33: - **Checks, not reminders.** `agentsmith verify` runs the checks in `.harness/verify.conf` and
> L43: AgentSmith, state December 2026: lean rules and your project's checks around Claude Code or Codex; understand and b

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-12", "2026-12-27"]
    y-axis "stars" 143 --> 147
    line [144, 145, 146, 146]
```

2026-11-28 144 → 2026-12-27 146（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab7a7220ac6c` · [字段定义](../../DATASET.md)*
