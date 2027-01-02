# DollarDill/beads-superpowers

⭐ 41 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/DollarDill/beads-superpowers) · [官网](https://algocents.com/beads-superpowers/) · 个人维护

**为 AI 编码代理提供流程纪律与持久记忆的插件**

以插件形式安装到 Claude Code、Codex、OpenCode 等编码代理中，配合 Beads（bd）任务跟踪器提供持久记忆：会话开始加载项目状态，会话结束生成交接记录。内置约 20 个技能（skills），按设计确认、测试先行、系统化调试、代码审查、完成验证、记忆整理等阶段组织，大型工作在五个检查点暂停等待用户确认。依赖 bd 1.4.0+，通过 brew 安装，各代理的插件接入方式不同，Claude Code/OpenCode/Codex 经过完整测试。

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

- 约 20 个技能覆盖设计确认、TDD、调试、审查到收尾的完整流程
- 基于 Beads 任务数据库的跨会话任务与经验记忆
- 会话交接（session-handoff）与记忆整理（memory-curator）机制
- 支持 12 种编码代理接入，其中 3 种经过完整测试

## 适用场景

- 让编码代理先与我确认设计再动手写代码
- 跨多个会话延续任务状态和已学到的经验
- 大改动时让代理在关键节点停下来等我确认

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **beads-superpowers makes your coding agent work like a careful engineer: it agrees the design with you, tests first
> L11: You ask and approve through your coding agent. The agent loads skills from beads-superpowers, changes your project 

## 星数曲线

```mermaid
xychart-beta
    title "DollarDill/beads-superpowers 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 33 --> 41
    line [34, 35, 36, 37, 40, 40]
```

2026-12-03 34 → 2027-01-02 40（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d463ed4903bf` · [字段定义](../../DATASET.md)*
