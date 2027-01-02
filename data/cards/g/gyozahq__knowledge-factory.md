# gyozahq/knowledge-factory

⭐ 7 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/gyozahq/knowledge-factory) · 组织维护

**让企业 agent 从纠错中沉淀知识与记忆的学习工厂**

构建在 LangChain 之上的企业级知识工厂：白天员工与 agent 正常协作、全部对话追踪到 LangSmith；夜间系统自动捕获对话中的纠正与不满，由 Deep Agent 聚类归因并产出修复（工作流、领域知识、标准作业或记忆），再通过 LangSmith 实验对照验证，经所有者批准后按公司/团队/个人/agent 四级权限分发。仅重复出现的模式会被写入，私有纠错不会泄露给他人。安装方式为向 Claude Code/Codex/OpenCode 粘贴指令由 agent 自行完成，需提供工作邮箱与 LangSmith API key。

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

- 夜间四步流水线：捕获纠错→Deep Agent 归因→LangSmith 实验验证→批准分发
- 知识按公司/团队/个人/agent 四级权限分层加载
- 仅重复模式（≥2 次对话或 ≥3 个瞬间）才写入知识
- 同日学习模式下个人经验 15 分钟内到达本人 agent

## 适用场景

- 让团队 agent 从每天的纠错中沉淀工作流与领域知识
- 按团队/个人权限隔离共享知识
- 审计 agent 哪些改进经实验验证后上线

## 场景标签

`Agent 框架` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Built on LangChain
> L5:  A knowledge factory finds where your team's agents fell short, turns it into tested workflows,
> L37: 1. **Catch:** a reader agent goes through each chat and notes where you had to correct the agent, got frustrated, o

## 星数曲线

```mermaid
xychart-beta
    title "gyozahq/knowledge-factory 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-25 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92ab0b3db3ff` · [字段定义](../../DATASET.md)*
