# PromptPartner/agentsmith

⭐ 146 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护 · 中文 README

**开源 agent harness：让 AI agent 交付前留下可验证证据**

围绕 Claude Code、Codex 等 coding agent 的工作流工具：为每类任务（代码、数据、文档、研究、营销、安全等）定义工作 profile，说明何为“完成”；`agentsmith verify` 运行项目自有检查并生成 receipt；无人值守运行采用 maker/checker 沙箱模式，限制网络与预算；内置对照评测框架衡量规则的实际作用。默认精简规则约 100 行，`--tier guided` 为较小或本地模型提供完整流程规则。安装提供 macOS/Windows/Linux 独立构建包，运行时不依赖 Python。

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

- `agentsmith verify` 运行 .harness/verify.conf 中的检查并写入 receipt
- 精简/引导（guided）两级规则：--tier guided 适配较小或本地模型
- 无人值守 maker/checker 运行：沙箱、无网络、预算与尝试次数上限
- 9 种工作 profile 定义各类任务的完成标准与证明形式

## 适用场景

- 为交给 coding agent 的任务建立完成前验证与证据留存
- 限制无人值守 agent 运行的范围与风险
- 按代码/文档/数据等任务类型为 agent 项目配置规则与检查

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: # AgentSmith — the open-source agent harness
> L25: Your agent can do the work. AgentSmith makes it prove the result. It runs your project's own
> L43: AgentSmith, state December 2026: lean rules and your project's checks around Claude Code or Codex; understand and b

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-03", "2026-12-12", "2026-12-17"]
    y-axis "stars" 143 --> 153
    line [152, 144, 145, 146, 146]
```

2026-11-18 152 → 2026-12-17 146（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `111c15adb2cc` · [字段定义](../../DATASET.md)*
