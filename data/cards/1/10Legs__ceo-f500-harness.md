# 10Legs/ceo-f500-harness

⭐ 10 · Shell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/10Legs/ceo-f500-harness) · 个人维护

**在 Claude Code 中模拟财富500强高管团队的治理型 agent 编排**

一个运行于 Claude Code 的 agent harness：以 17 个具名高管角色（CEO/CFO/GC/CISO 等）组成虚拟领导层，通过 Decision Authority Matrix 按金额分级路由审批、自动法务触发条件、Stop-the-Line 停工权限和 7 阶段 initiative 生命周期实现公司治理流程。由 17 个 agent、17 个 slash 命令、18 个技能库（SOX、M&A、危机等）和 hooks 四类机制承载，状态持久化在 initiatives/ 与 registers/ 目录中作为审计轨迹。面向以 Chief of Staff 身份对话的用户；外部研究功能需配置 Apify MCP 与 API token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个高管 agent，各带权限级别、硬性约束与退出状态信号
- Decision Authority Matrix 按 $50K/$1M/$10M 分级路由审批
- GC 与 Internal Audit 两个不可合并的独立角色，任意 agent 可触发停工
- Apify MCP 固定 actor 目录的治理式网络研究，含来源引用与成本控制

## 适用场景

- 用治理流程管理一个创意从 /ideate 到 /end-initiative 的完整生命周期
- 按金额分级模拟企业预算审批与法务审查
- 配置 Apify 后执行竞争情报、监管监测、SEC 文件研究

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: An AI agent harness that implements a complete Fortune 500 executive leadership team inside Claude Code. Specialized
> L9: It implements a **corporate governance layer** on top of Claude. Agents don't just answer questions — they operate w
> L26: 1. **Agents** (`.claude/agents/`) — 17 executive personas with subagent frontmatter, each with explicit authority l

## 星数曲线

```mermaid
xychart-beta
    title "10Legs/ceo-f500-harness 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `522f872ae3b4` · [字段定义](../../DATASET.md)*
