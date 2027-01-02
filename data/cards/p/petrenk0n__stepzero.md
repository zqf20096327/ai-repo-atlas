# petrenk0n/stepzero

⭐ 52 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/petrenk0n/stepzero) · 个人维护

**在自己硬件上训练小型 LLM 的教程代码库与实时仪表盘**

一个 PyTorch 代码库加配套课程与本地仪表盘：代码覆盖 tokenization、decoder-only Transformer 预训练（MoE、MLA、局部注意力、循环块、多残差流）、PPO、SFT、LoRA、DPO、GRPO、模型安全实验、评估与数据清洗；课程以 18 课形式在仪表盘 Labs 页提供可运行实验卡。目标用户是无 ML 背景但想理解 LLM 训练原理的学习者，可手动执行，也可通过读取 AGENTS.md 的编码代理代为配置环境。产出为 28.8M–277M 参数的预设模型。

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

- 18 节交互式课程，含可运行实验卡与代码查看按钮
- 覆盖预训练、SFT、LoRA、DPO、GRPO 与模型安全实验全流程
- 本地仪表盘实时流式展示指标、样本、日志与配置差异
- 提供 tiny/small/medium 三档预设，对应不同 GPU 内存

## 适用场景

- 在自己的 GPU 上动手理解 LLM 训练原理
- 通过改变单一变量（优化器、损失掩码等）做消融实验
- 用 TinyStories 快速训练一个能续写短故事的基础模型
- 配合编码代理自动完成环境配置与实验启动

## 场景标签

`教程课程` `模型训练` `强化学习` `微调` · 领域:学习与行业

## 证据(README 行号)

> L3: StepZero is a small PyTorch codebase, a set of lessons that walk through it, and a local
> L151: ## Lessons
> L18: Anyone who wants to understand how LLMs learn, and who learns best by changing one thing

## 星数曲线

```mermaid
xychart-beta
    title "petrenk0n/stepzero 星数(近 14 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 56
    line [8, 25, 38, 39, 42, 44, 46, 47, 48, 49, 50, 51, 52, 52]
```

2026-12-07 8 → 2027-01-02 52（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8064ceffc665` · [字段定义](../../DATASET.md)*
