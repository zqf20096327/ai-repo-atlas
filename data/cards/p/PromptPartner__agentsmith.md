# PromptPartner/agentsmith

⭐ 145 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护 · 中文 README

**给编码 agent 加验证与凭据的开源约束工具**

AgentSmith 是一个面向编码 agent 的开源 harness：在 Claude Code、Codex 等 agent 外围提供精简规则层与项目自有检查。核心机制包括 `agentsmith verify` 运行 `.harness/verify.conf` 中的检查并记录回执、无人值守 maker/checker 沙箱运行（无网络、预算与次数上限）、以及对比 lean/guided/无规则三种配置的事前固定评测。提供独立可执行文件安装（含运行时，无需 Python），另有向导式引导设置与让 agent 按 AGENT-INSTALL.md 自装的路径。安装脚本未签名，macOS/Windows 可能需系统确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `agentsmith verify` 运行项目检查并写回执（proof before done）
- 精简规则约 100 行，`--tier guided` 为小型/本地模型保留完整流程规则
- 无人值守 maker/checker：沙箱、无网络、预算与尝试上限
- 9 种工作 profile 定义'完成'的证明标准

## 适用场景

- 给现有项目的编码 agent 加最小规则与可复核检查
- 带预算与合并人把关的无人值守 agent 运行
- 对比不同规则档位对任务通过率的实际影响

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L9: # AgentSmith — the open-source harness for coding agents
> L22: Your agent can do the work. AgentSmith makes it prove the result. It runs your project's own
> L40: AgentSmith, state December 2026: lean rules and your project's checks around Claude Code or Codex; understand and b

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-12-03", "2026-12-05"]
    y-axis "stars" 142 --> 175
    line [173, 172, 154, 152, 144, 145, 145]
```

2026-11-02 173 → 2026-12-05 145（-28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5afc0b00056a` · [字段定义](../../DATASET.md)*
