# Vinay-Umrethe/heretic

⭐ 953 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/Vinay-Umrethe/heretic) · [官网](https://heretic-project.org) · 个人维护

**面向本地模型用户的免训练 LLM 行为修改工具**

对可在本地硬件运行的 LLM 做免训练修改：默认移除审查/拒绝行为，另支持降低 slop、讨好、幽默、改变情感对齐、缩短回答等，通过 TOML 配置文件选择目标行为。机制上组合可插拔 modifier（默认任意秩消融 ARA，另提供 abliteration）与基于 Optuna 的 TPE 超参优化器，用对比示例提示词和 scorer 插件驱动。支持多数稠密模型、部分多模态、MoE 与混合架构，运行前自动基准测试选批次大小，处理后可保存、上传 Hugging Face 或做基准测试。依赖 Python 3.10+ 与 PyTorch 2.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练行为修改：默认移除拒绝/审查，另附 noslop/nosyco/terse 等配置
- 可插拔 scorer 与 modifier，支持自定义插件路径加载
- 可复现模型：reproduce.json 清单支持自动重建并校验权重哈希
- 支持 bnb_4bit 量化处理以降低处理时 VRAM 占用

## 适用场景

- 在本地显卡上对自己的模型做审查移除处理
- 调整模型的回答风格（更简短/更少讨好）
- 上传带复现清单的修改后模型到 Hugging Face

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: ### Training-free language model modification
> L30: language models. It does not perform expensive training; rather, it uses
> L136: `modifier.py`) with a TPE-based hyperparameter optimizer

## 星数曲线

```mermaid
xychart-beta
    title "Vinay-Umrethe/heretic 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 608 --> 984
    line [639, 678, 821, 885, 953]
```

2026-12-05 639 → 2026-12-10 953（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74d9846c2c98` · [字段定义](../../DATASET.md)*
