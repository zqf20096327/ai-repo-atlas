# petrenk0n/stepzero

⭐ 48 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/petrenk0n/stepzero) · 个人维护

**在本地硬件上训练小型 LLM 的教程代码库与实时仪表盘**

StepZero 是一个小型 PyTorch 代码库，配有一系列课程和一个本地仪表盘：用户在仪表盘中启动训练、实时查看指标/样本/日志，并用训练好的模型做文本续写。代码覆盖分词、decoder-only Transformer 预训练（含 MoE、MLA、局部注意力等）、PPO、SFT、LoRA、DPO、GRPO、玩具安全实验、评测与数据清洗。面向没有 ML 背景但想理解 LLM 学习过程的学习者，可手动完成，也可借助读取 AGENTS.md 的编码代理搭建设置。训练产出为基础模型与 1.2M 参数的窄任务聊天模型，并非通用助手。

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

- 17 节课程配可运行实验卡片与交互图表，从损失曲线讲到 RLVR 与模型安全
- 仪表盘实时流式展示 metrics、samples、logs 与 config diff，支持多 run 叠加对比
- tiny/small/medium 三档预设覆盖 8GB 到 80GB GPU 与 Apple Silicon
- 附 GPU 吞吐基准、KV-cache 基准与参数/step-0 loss 校验脚本

## 适用场景

- 在自有笔记本或 GPU 上从零跑通小型 LLM 预训练与后训练
- 通过改一个变量看结果的方式学习 Transformer、优化器与对齐算法
- 借助编码代理自动完成环境搭建并跟学课程
- 在自己的 PyTorch 脚本里写入 Monitor 日志并接入仪表盘查看

## 场景标签

`教程课程` `模型训练` `微调` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L3: StepZero is a small PyTorch codebase, a set of lessons that walk through it, and a local
> L18: Anyone who wants to understand how LLMs learn, and who learns best by changing one thing
> L153: Lessons open in the dashboard's Labs tab with in-browser diagrams and plots alongside

## 星数曲线

```mermaid
xychart-beta
    title "petrenk0n/stepzero 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 4 --> 52
    line [8, 25, 38, 39, 42, 44, 46, 47, 48, 48]
```

2026-12-07 8 → 2026-12-19 48（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `90936764cafd` · [字段定义](../../DATASET.md)*
