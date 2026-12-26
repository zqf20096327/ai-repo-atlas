# 19PINE-AI/user-as-engram

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/19PINE-AI/user-as-engram) · [官网](https://01.me/research/user-as-engram/) · 个人维护

**论文配套库：把用户事实写入内容寻址记忆表实现个性化**

"User as Engram"（arXiv:2606.19172）的论文、代码、数据与交互站点仓库。方法将每个用户的个性化内容表示为对 Engram 模型哈希键控记忆表的局部参数编辑，推理技能则由全体用户共享的适配器承载；README 报告与逐用户 LoRA 相比的间接推理准确率、干扰与存储量对比数字。仓库自含训练/评测 harness、实验脚本、合成用户事实数据集、结果 JSON、LaTeX 论文源码与 React 站点，REPRODUCE.md 给出从笔记本级到完整训练的四级复现指南，训练步骤需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户事实以内容寻址记忆表局部编辑写入，主干参数保持逐位不变
- 仓库自含：harness（vendored nanochat）、实验脚本、合成数据、结果 JSON 均在库内
- 四档复现指南，最快路径无需 GPU 即可重建全部 39 张论文图
- 包含 Mini-Engram、Qwen3-8B 上的机制后续实验记录

## 适用场景

- 复现论文中的个性化记忆编辑实验与图表
- 研究参数化记忆编辑与逐用户 LoRA 基线的对比
- 在 Engram 模型上开展知识编辑方向实验

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L8: A user's facts become a few rows in a content-addressed memory table — not a
> L12: hash-keyed memory table of an Engram model,
> L40: |`code/`|Everything to run the experiments: the training/eval **harness** (`nanochat_harness/`, vendored, with our 

## 星数曲线

```mermaid
xychart-beta
    title "19PINE-AI/user-as-engram 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-27 18 → 2026-12-26 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1c6d633e271b` · [字段定义](../../DATASET.md)*
