# intel/dokimi

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/intel/dokimi) · [官网](https://intel.github.io/dokimi/) · 组织维护

**评测 agent 上下文（技能/MCP 文档/仓库指引）是否有效的 A/B 测试工具**

Dokimi 为编码 agent 的上下文资产提供配对实验评测：同一评测集在有/无某项变更两种条件下运行，由同一评分器打分并给出 p 值差异。支持技能新旧知识对比分析（四种结果判定）、仓库扫描检测过时指引、CLI/MCP 文档辅助效果验证，以及带容器的编码任务评分会话。扫描不调用模型，agent 实验需所选 provider 或已登录的 harness。以 pip 包分发，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配对 on/off 实验设计，同一评分器输出差异与 p 值
- 技能内容新颖性分析：改进/已知/仍缺失/变差四种判定
- 仓库扫描检测过时指引，扫描不产生模型调用
- scorecard 子命令生成 AI-Ready 徽章与十二项行动报告

## 适用场景

- 为产品编写 agent 技能前先验证草稿是否真正有效
- 检查仓库指引对编码 agent 是否可被加载且未过时
- 评估 MCP 文档服务器对 agent 回答的帮助程度
- 在 CI 中依据指引检查结果设置门禁

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L54: Then follow reviewing a skill or repository for the next step and its cost. Agent experiments need the selected pro

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 38 --> 53
    line [39, 40, 41, 42, 44, 45, 48, 51, 52, 52]
```

2026-11-23 39 → 2026-12-22 52（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `16082f62a72f` · [字段定义](../../DATASET.md)*
