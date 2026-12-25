# NEUIR/LongMab-PO

⭐ 10 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NEUIR/LongMab-PO) · [官网](https://passionate11.github.io/LongMab-PO-project-page/) · 组织维护 · 中文 README

**面向研究者的多臂老虎机引导长上下文 DPO 偏好优化流水线**

ACL 2026 论文 LongMab-PO 的官方实现仓库：将长文本分块选择建模为多臂老虎机问题，用探针推理链相似度初始化臂价值，经 UCB 多轮 rollout 选出 Top-K 信息块，构造 DPO 偏好对训练长上下文模型。提供三阶段数据合成脚本、基于 LLaMA-Factory 的 LoRA DPO 训练配置与 vLLM 评测脚本，覆盖 Llama-3.1-8B 与 Qwen-2.5-7B 两个骨干，并发布合并权重、结果数据集及 CPU 零下载演示入口。训练需 4×80GB GPU，评测数据需自行从 Google Drive/LongBench 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UCB 多臂老虎机分块采样（T=30 轮、Top-K=4、α=1.0）构造 DPO 偏好对
- 三阶段数据合成流水线脚本，支持环境变量覆写
- 发布合并后的 Llama/Qwen 权重与 5 项长上下文 QA 基准结果表
- CPU 上 <1s 的零下载 MAB rollout 演示与单元测试

## 适用场景

- 复现论文的长上下文 DPO 训练与评测结果
- 为自己的长上下文任务合成 DPO 偏好数据
- 直接下载已合并权重做长上下文 QA 评测
- 在 CPU 上体验 UCB rollout 与偏好对构造逻辑

## 场景标签

`微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L64: **LongMab-PO** leverages a Multi-Armed Bandit (MAB) rollout strategy to identify the most informative chunks from a
> L130: Requires Python >= 3.10 (tested on Python 3.10.15) and CUDA GPUs:
> L185: ### 3. DPO Training (LLaMA-Factory)

## 星数曲线

```mermaid
xychart-beta
    title "NEUIR/LongMab-PO 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65c473880f10` · [字段定义](../../DATASET.md)*
