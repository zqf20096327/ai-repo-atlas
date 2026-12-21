# eddyzzl/marvis-risk-agent

⭐ 333 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/eddyzzl/marvis-risk-agent) · 个人维护 · 中文 README

**面向信贷风控团队的本地 Agent 工作台：覆盖建模到策略**

MARVIS 是本地优先的信贷风控 Agent 平台：用户以自然语言描述业务目标，Agent 请求缺失文件与定义、生成可审查计划、在责任门暂停等待人工确认，随后运行确定性工具，返回真实数据集、证据、模型、策略代码与报告。模块覆盖数据处理、标签与特征工程（IV/KS/AUC/PSI）、模型开发与验证（PMML 评分比对）、策略开发、Vintage 分析、贷后与催收评分卡、监控与组合分析，并保留任务材料与审计记录。桌面端支持中英双语；当前仅支持本地分析与人工确认，线上实时拦截需机构自行集成部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七类桌面工作流入口：数据处理、特征分析、风险分析、组合分析、模型开发、模型验证、策略开发
- Agent 编排工作流并以确认门+确定性工具运行，产出可审查的证据与报告
- 本地批量评分带逐账户原因码，并与 PMML 逐行比对后才开放单笔评分
- 支持插件、钩子与用户自编 Workflow 模板（Skill）扩展能力

## 适用场景

- 开发、验证并本地评分信贷申请/行为/催收评分卡
- 对客户群恶化或欺诈信号做数据调查、特征分析与策略回测
- 贷后预警、额度调整情景测算与催收评分卡开发
- 监控模型与策略稳定性并沉淀可追溯的风控知识记忆

## 场景标签

`工作流自动化` `金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L23: MARVIS is a local-first, governed credit-risk Agent platform—not a chatbot
> L148: |**Model development**|Build binary, regression, and multiclass recipes; check modeling readiness; run governed re

## 星数曲线

```mermaid
xychart-beta
    title "eddyzzl/marvis-risk-agent 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 326 --> 406
    line [397, 398, 397, 398, 399, 400, 399, 348, 332, 333]
```

2026-11-22 397 → 2026-12-21 333（-64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b8d9af05c9b8` · [字段定义](../../DATASET.md)*
