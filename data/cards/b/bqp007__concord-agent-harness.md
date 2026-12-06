# bqp007/concord-agent-harness

⭐ 5 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bqp007/concord-agent-harness) · [官网](https://bqp007.github.io/concord-agent-harness/) · 个人维护

**给 AI 编码代理加治理层的命令工作流：计划审批、测试先行、独立评审**

Concord 是面向 AI 编码代理的治理层，将决策、编写、评判三种角色分离：用户批准并提交，模型写计划与测试，标准库 Python 调度器运行验收命令并记录判定，新评审代理按风险等级复审。七条承诺由可复现的退出码测试保证（如计划哈希绑定 APPROVE、范围外修改拒绝运行、全员运行记账）。需要 bash、git、Python 3.9+ 和 Claude Code；明确声明不是沙箱，代理以用户身份运行命令。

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

- 七条治理承诺各配可复现退码测试（如编辑过的计划退出 11）
- dispatcher 自行重跑验收命令，PASS 需全部结果符合预期
- 每次运行、判定、原因与发现均记录在账本，覆盖项在报告首列
- 浏览器治理视图：工单流程图、记录与决策控制，仅监听 127.0.0.1

## 适用场景

- 用 Claude Code 做开发时要求计划先经人工批准
- 低成本模型写代码、按风险分级评审并留存全部判定记录
- 审计每次代理运行的通过依据与覆盖项操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A **harness** is the system around a model that lets it act as an agent: prompts, tools, skills, orchestration. **G
> L15: Concord is a governance layer for coding agents. It separates three roles that one agent session would otherwise ho
> L75: The install backs up and edits `~/.claude/CLAUDE.md` and `~/.claude/settings.json`, letting `gh`, `git push`, `git 

## 星数曲线

```mermaid
xychart-beta
    title "bqp007/concord-agent-harness 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-02 4 → 2026-12-06 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0bf189bcf98b` · [字段定义](../../DATASET.md)*
