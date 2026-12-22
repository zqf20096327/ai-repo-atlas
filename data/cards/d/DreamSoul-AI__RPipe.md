# DreamSoul-AI/RPipe

⭐ 25 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DreamSoul-AI/RPipe) · 个人维护 · 中文 README

**给科研人员的可复制修改实验流水线代码起点**

RPipe 是研究项目的代码模板：用 study.yaml 与 experiment_config.yaml 描述实验条件与随机种子，按 plan → make → launch → process → report 的流程执行训练与评测，产物与数据放在源码树外并由唯一 write 环节定稿。采用 structure/flow 两柱设计，以 Python 包（pip install -e）方式安装运行，提供 CPU 最小示例（8 个合成样本）作为入门路径，CI 覆盖 Ubuntu/Windows 与 Python 3.10/3.13 的 CPU 检查，不承诺跨项目稳定 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- study.yaml/experiment_config.yaml 配置化描述实验条件与 seed
- plan --show-config 预览有效配置且不写运行产物
- structure/flow 两柱设计与唯一正式结果写入机制
- 提供 CPU 最小研究示例，无需下载数据或 GPU

## 适用场景

- 为课题复制一份可跑通的实验流水线模板
- 管理多条件、多种子的一组对比实验与结果比较
- 将数据、权重与产物置于源码树外并保留旧版本结果

## 场景标签

`科研工具` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L3: **从一个可运行、可修改的研究流水线开始你的课题。**
> L5: RPipe（Research Pipeline）是一个研究项目的代码起点：用配置描述实验条件，连接数据、模型和训练方法，再执行实验、保存结果并做比较。你可以复制或 fork 本仓，先跑通小实验，再直接修改代码适应自己的课题，后续由该
> L56: 执行阶段为 `prepare → execute → collect → summarize → write → process`。worker 返回草稿和收尾观察，由持权的 run 经唯一 write 定稿。研究者可以直接调整部

## 星数曲线

```mermaid
xychart-beta
    title "DreamSoul-AI/RPipe 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e5100474612d` · [字段定义](../../DATASET.md)*
