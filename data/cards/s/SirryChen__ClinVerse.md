# SirryChen/ClinVerse

⭐ 11 · Python · Apache-2.0 · 推送 2026-11-14 · [GitHub](https://github.com/SirryChen/ClinVerse) · 组织维护 · 中文 README

**医疗智能体的多智能体诊断训练与评估环境**

基于 EHR 数据构建的多智能体临床环境，通过多轮临床问诊训练与评估医疗 agent：双层患者模拟、ClinLab 辅助的检查结果生成、五维评分（ICR/TOC/ATC/DSA/DCA）与 agent 自进化机制。数据来自 MIMIC-IV、SICdb、Synthea 等公开医疗数据集；agent 实现 reset/act/observe 协议即可接入，环境提供 Python 入口与 HTTP API 服务；附带 ClinLab-2B 检查模型及其 LoRA 训练流程。论文被 KDD 2027 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层患者模拟与 ClinLab 检查结果生成组成的多轮问诊环境
- 五维评估指标（ICR、TOC、ATC、DCA、DSA）输出逐例分数与汇总
- agent 实现 reset/act/observe 三接口即可接入评估或训练
- 提供 HTTP 环境入口 run_api_server.py 与 ClinLab-2B 本地部署

## 适用场景

- 训练并评估能完成多轮临床问诊的医疗 agent
- 在标准化病例流上批量对比不同 agent 或训练方法
- 为 MemRL 类记忆训练方法生成带评分的交互轨迹

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: ClinVerse is an EHR-grounded multi-agent environment for training and evaluating medical agents through multi-turn c
> L92: Select another implementation with `--agent my_package.my_agent:MyAgent`. The evaluator writes trajectories, per-ca
> L105: A trainer implements `context(episode)`, `update(record)` and `save(path)`. It receives the presentation and tools

## 星数曲线

```mermaid
xychart-beta
    title "SirryChen/ClinVerse 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `632ca29a582d` · [字段定义](../../DATASET.md)*
