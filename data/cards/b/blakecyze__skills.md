# blakecyze/skills

⭐ 11 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/blakecyze/skills) · 个人维护

**面向 AI 编码 agent 的技能库集合：代码/文案/编排/设计等十库**

为 AI 编码 agent 提供十个技能库，覆盖代码、文案、编排、界面设计、产品反馈、设计研究、QA、仓库地图等，适用于 Claude Code、Cursor、Codex 及其它能读取技能文件的 agent。每个库将判断转化为具体规则或检查项，规则须可对源码评估，对比度等数值由脚本计算。通过 npx 安装，各库亦可作为 Claude Code 插件安装，独立仓库（kanso/mimesis/swarm）仍在维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个技能库覆盖代码、文案、编排、设计、QA 等方面
- 每条规则可对照源码评估，数值由脚本计算
- 支持 npx 安装与 Claude Code 插件安装
- swarm 支持并行分发任务并在成本上限内交由更便宜的模型执行

## 适用场景

- 为 Claude Code / Cursor 等配置代码与设计相关技能
- 将大任务拆分并行执行并在成本上限下选择最优方案
- 审计与去除 AI 生成文案中的机器痕迹
- 对界面做布局、可访问性、动效等设计细化

## 场景标签

`多智能体` `AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Ten skill libraries for AI coding agents: code, prose, orchestration, interface design, product delight, design rese
> L5: Each library turns judgement into a concrete decision or check: which code to delete, what makes a sentence weak, wh

## 星数曲线

```mermaid
xychart-beta
    title "blakecyze/skills 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c020b40b2d40` · [字段定义](../../DATASET.md)*
