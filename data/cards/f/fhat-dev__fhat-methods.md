# fhat-dev/fhat-methods

⭐ 3 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fhat-dev/fhat-methods) · [官网](https://fhat.dev) · 组织维护

**供 coding agent 调用的数值与 AI4Science 方法技能库**

fhat 将经典与近期的数值方法（时间积分、误差估计、晶体结构生成等）整理成 Agent Skill 格式的条目：每个方法目录含 SKILL.md（适用条件、算法、移植步骤）、meta.yaml（方法属性与证据）、参考实现、移植后检查用例与复现验证脚本。方法发布前经人工审阅。支持通过 MCP server 让 agent 按问题选择方法并拉取技能，或直接复制技能文件夹到本地技能目录使用。代码 MIT、文本 CC BY 4.0 双许可分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个方法含 SKILL.md、meta.yaml、参考实现、移植检查与验证脚本
- MCP server 按问题对方法排序并说明排除理由后拉取技能
- 支持 Claude Code / Codex 本地技能目录与手动阅读使用
- 索引条目指向外部项目指南的固定 commit 且声明不验证

## 适用场景

- 让 coding agent 按适用条件选择数值方法并移植到我的求解器
- 为时间积分、误差估计、晶体结构生成问题查找可验证的方法
- 用验证脚本核对我移植实现的收敛阶等关键声明

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  Numerical and AI-for-science methods, written for agents.
> L21: fhat is a curated library of such methods, classical and recent, each written as an Agent Skill. A skill tells the 
> L29: |`SKILL.md`|The method for an agent to read: the problem, when to use it and when not to, the algorithm, how to por

## 星数曲线

```mermaid
xychart-beta
    title "fhat-dev/fhat-methods 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `484784322a1c` · [字段定义](../../DATASET.md)*
