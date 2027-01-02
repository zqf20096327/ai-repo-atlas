# Leeroo-AI/kapso

⭐ 232 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Leeroo-AI/kapso) · [官网](https://docs.leeroo.com/docs) · 组织维护

**面向开发者的自动实验引擎：跑实验、部署最优解、沉淀经验库**

Kapso 是一个开源引擎：给定目标与成功标准后，从领域 harness 出发运行一棵实验树（提出假设、实现、由独立评估器验证），把最优解部署到目标栈，并从每次运行中归纳带置信分与适用边界的经验条目存入经验库（构建在 git 上，支持 share/list/update）。通过编码代理 CLI 执行推理（无直接 API 回退），模型可配置，提供 Claude Code/Codex 插件、Python 包与 CLI。部署目标支持 Docker、Modal、BentoCloud、LangGraph Platform。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实验树搜索：假设提出、分支实现与指纹化评估器验证
- 经验库学习：每条 lesson 带置信分、适用边界与证据，可选 A/B 检验
- 部署适配：Docker/Modal/BentoCloud/LangGraph Platform 目标与健康检查
- 模型无关：默认模型与编码代理均可在单一配置文件中替换

## 适用场景

- 在 Kaggle 类 ML 竞赛上自动迭代提交方案（MLE-Bench 场景）
- 关系数据上的预测建模实验与最优方案部署
- 算法优化问题的长程自动搜索（ALE-Bench 场景）
- 把团队实验经验沉淀为可复用的领域 harness 与经验库

## 场景标签

`Agent 框架` `MLOps` · 领域:Agent 开发

## 证据(README 行号)

> L47: Kapso is an open-source engine that runs experiments, deploys the best solution, and learns from every run. It star
> L53: Over time the domain harness carries a bank of lessons: the experimented best practices of that environment. Kapso 
> L61: |**Deployment**|`.deploy()`|A shorter experimentation of the same kind adapts the best solution to the target stack

## 星数曲线

```mermaid
xychart-beta
    title "Leeroo-AI/kapso 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-23", "2026-12-24", "2027-01-02"]
    y-axis "stars" 122 --> 243
    line [132, 139, 153, 213, 218, 222, 227, 229, 230, 231, 233, 231, 232, 232]
```

2026-11-07 132 → 2027-01-02 232（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `88e75c5a7a5c` · [字段定义](../../DATASET.md)*
