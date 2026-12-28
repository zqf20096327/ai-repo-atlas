# anthropics/uplifting-biomolecular-modeling

⭐ 431 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/uplifting-biomolecular-modeling) · 组织维护

**为科研人员提供 30+ 加速版生物分子开源模型的优化实现库**

收录结构预测、蛋白质设计、基因组学与蛋白质语言建模等任务的 30 多个开源模型的加速版本（kit），运行原始权重。每个 kit 含 fast/exact/big/off 四种模式，在 H100 上结构预测模型平均约 4 倍提速，仅限 NVIDIA GPU，仅在 H100 SXM 上验证。参考实现，不再维护、不接受贡献；x86-64 Linux + Docker + NVIDIA GPU 驱动 580+ 才能运行示例。附论文基准与安全注意事项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 模型的加速 kit，运行原始权重，含 4 种运行模式（fast/exact/big/off）
- 覆盖结构预测（AlphaFold 3、Boltz-2、Chai-1 等）与基因组学（Borzoi、Enformer、Evo 2 等）多任务
- 提供 Docker 镜像构建与示例工作流（Chai-1 折叠示例）
- 附论文基准数据及各 kit 提速倍数表

## 适用场景

- 在 NVIDIA GPU 上加速运行蛋白质结构预测模型
- 做蛋白质结合子设计或从头结构生成研究
- 加速基因组学模型（如增强子/染色质可及性预测）的推理

## 场景标签

`科研工具` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L3: Faster versions of more than 30 open models for structure prediction, protein design, genomics and protein language 
> L49: |Task|Kit|Speedup|Original's main code license|
> L56: ||Chai-1|6.4×|Apache-2.0|

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/uplifting-biomolecular-modeling 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 393 --> 434
    line [396, 397, 398, 399, 401, 402, 403, 404, 408, 410, 409, 410, 413, 414, 417, 421, 425, 428, 429, 430, 431, 431]
```

2026-11-29 396 → 2026-12-28 431（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bc0e0f01b52b` · [字段定义](../../DATASET.md)*
