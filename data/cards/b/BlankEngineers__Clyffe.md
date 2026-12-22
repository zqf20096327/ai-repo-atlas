# BlankEngineers/Clyffe

⭐ 30 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/BlankEngineers/Clyffe) · 组织维护

**从零训练的 LittleBit-2 二进制化小型语言模型（实验性）**

Blank Engineers 发布的实验性 decoder-only Transformer 语言模型，从随机初始化训练，不使用预训练权重、外部 AI API 或知识蒸馏；全部权重矩阵（含 embedding 与 lm_head）采用 LittleBit-2 二进制潜因子表示（v0.1.1 覆盖 99.76% 参数，.pt 文件 94,817 字节）。推理 100% 离线，通过 CLI（run_clyffe.py）或本地 web dashboard 运行 int32 打包的二进制因子。许可证为 All Rights Reserved，仅允许公开查看与展示，禁止复制、修改与再分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全模型 LittleBit-2 二进制潜因子表示（含 embedding 与 lm_head），实际 1.1727 BPW
- 零预训练权重、零蒸馏、零外部 LLM API 的从零训练
- 100% 离线打包推理，CPU 平均延迟约 51.5 ms，峰值 Python 内存约 0.37 MB
- 提供 Dense/LittleBit-SVD/SmoothSign/STE 四种 checkpoint 的并排对比审计

## 适用场景

- 本地离线运行二进制量化语言模型并查看生成结果
- 对比 Dense 控制组与多种 LittleBit-2 量化 checkpoint 的验证指标
- 研究原生低比特表示在全部权重矩阵上的应用

## 场景标签

`模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L13: **Clyffe** is an independently initialized, independently trained experimental language model built from random ini
> L23: - **100% Offline Packed Inference:** Executes directly on `int32`-packed binary factors and FP16 scales via CLI (`r

## 星数曲线

```mermaid
xychart-beta
    title "BlankEngineers/Clyffe 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-06", "2026-12-22"]
    y-axis "stars" 3 --> 32
    line [5, 29, 30, 30]
```

2026-11-26 5 → 2026-12-22 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3dfc1109dcc6` · [字段定义](../../DATASET.md)*
