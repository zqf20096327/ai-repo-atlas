# thunlp/Memory-or-Calibration

⭐ 8 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/thunlp/Memory-or-Calibration) · 组织维护 · 中文 README

**审计上下文压缩器是否真正编码样本自身历史的评测工具**

面向上下文压缩方法（AutoCompressor、Gist、ICAE、Q-Former、Activation Beacon）的审计工具：通过将每个样本的记忆替换为另一条轨迹的记忆（Mismatch 臂），把总 NLL 降幅分解为校准项与内容项，输出逐样本分解结果与配对 bootstrap 置信区间。提供 scripts/reproduce.sh 重建全部表格（19 个测试，CPU 约 1 分钟），模型权重需从 Hugging Face 原始仓库自行下载。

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

- 单次额外前向传播将 NLL 降幅分解为校准项与内容项
- 五种条件打分（Recent/Gold/Mismatch/FullRawWindow/Raw 系）
- reproduce.sh 一键重建表格并逐字节比对（CPU 可运行）
- 标准库依赖，pip install -e . 即可安装

## 适用场景

- 评估自己训练的上下文压缩器记忆了多少样本内容
- 对比不同压缩 checkpoint 的内容项而非总降幅
- 复现论文中的 NLL 分解表格

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Auditing whether context compressors actually encode each instance's history.**
> L60: `scripts/reproduce.sh` recomputes all four cells directly from the per-sample files. Don't compare absolute NLLs ac
> L84:   audit/          NLL scoring, five-arm construction, decomposition

## 星数曲线

```mermaid
xychart-beta
    title "thunlp/Memory-or-Calibration 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-17 7 → 2026-12-26 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8f653f249fda` · [字段定义](../../DATASET.md)*
