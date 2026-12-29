# psychbruce/FMAT

⭐ 16 · R · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/psychbruce/FMAT) · [官网](https://psychbruce.github.io/FMAT/) · 个人维护 · 中文 README

**用 BERT 掩码填空测量概念联系的社会计算 R 方法包**

FMAT 是基于概率的社交计算方法与 R 包，通过 BERT 系列掩码语言模型的填空概率，将态度、偏见、刻板印象、社会规范等概念关联测度为命题式语义表示，方法论文发表于 JPSP。工作流为三步：下载 BERT 模型、设计查询、运行得到概率估计；提供模型信息查询、掩码 token 自动适配、GPU 加速等机制。需 R 环境配合 Python（transformers/huggingface-hub/torch），默认 CPU 运行，NVIDIA GPU 可选加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 BERT 掩码填空概率测度概念关联与偏见
- 自动适配不同 BERT 变体的掩码 token 与全词匹配
- 提供 12 个经典英文模型及 32 英文+32 中文模型清单
- 支持 NVIDIA GPU 加速（FMAT_run 可指定 GPU 设备）

## 适用场景

- 测量自然语言中的态度、刻板印象与社会规范
- 跨英文/中文语料对比文化群体偏见研究
- 心理学与社会科学的计算文本分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: The *Fill-Mask Association Test* (FMAT) is an integrative, probability-based social computing method using [BERT Mod
> L119: Use `set_cache_folder()` to change the default HuggingFace cache directory from "%USERPROFILE%/.cache/huggingface/
> L133: Use `FMAT_run()` to get raw data (probability estimates) for further analysis.

## 星数曲线

```mermaid
xychart-beta
    title "psychbruce/FMAT 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2c4a92dc20ab` · [字段定义](../../DATASET.md)*
