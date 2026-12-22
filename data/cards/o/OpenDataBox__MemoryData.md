# OpenDataBox/MemoryData

⭐ 155 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/OpenDataBox/MemoryData) · [官网](https://arxiv.org/abs/2606.24775) · 组织维护 · 中文 README

**LLM 智能体记忆系统的统一基准评测套件**

面向 LLM 智能体记忆系统的开源基准套件，覆盖长对话问答、跨会话推理与多轮数据库操作等 5 个评测负载，通过统一入口 `main.py` 与 YAML 预置文件运行 22 种方法，方法与任务独立配置。除端到端评测外，还提供 4 个针对表示存储、抽取、检索路由与维护的模块级微基准。运行需 Linux、Conda 与 OpenAI 兼容端点；DB-Bench 需本地 Docker 运行 MySQL，MemoRAG 预置需 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一启动器运行 5 个评测负载与 22 个方法预置
- 端到端评测与 4 个模块级微基准（存储/抽取/检索/维护）
- 结果、代理状态与检索缓存按 `--artifact_root` 结构化保存
- 评测数据打包于 Zenodo 供复现实验

## 适用场景

- 在相同任务与评分规则下比较不同记忆方法
- 评估记忆读写开销与任务性能的权衡
- 复现论文中的 LoCoMo、LongMemEval 等实验结果

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L35: **MemoryData is an open-source benchmark suite for memory systems in LLM agents.** It helps researchers and develop
> L37: **End-to-end evaluation** supports five workloads and 22 method presets through a common interface. Methods and tas
> L63: For a first run, use the default Long Context preset to answer one EventQA question from MemoryAgentBench. This che

## 星数曲线

```mermaid
xychart-beta
    title "OpenDataBox/MemoryData 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-12", "2026-12-19", "2026-12-22"]
    y-axis "stars" 151 --> 156
    line [152, 153, 154, 155, 155]
```

2026-11-23 152 → 2026-12-22 155（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1947fc37a7e4` · [字段定义](../../DATASET.md)*
