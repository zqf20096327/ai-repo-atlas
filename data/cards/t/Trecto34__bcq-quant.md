# Trecto34/bcq-quant

⭐ 7 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Trecto34/bcq-quant) · [官网](https://huggingface.co/Trecto) · 个人维护

**面向 AMD BC-250 的混合编解码量化格式与量化工具链**

BCQ 是为 AMD BC-250（gfx1013、16 GB 共享 GDDR6）设计的混合编解码权重格式，按各 MoE 专家的路由质量与敏感度用背包算法分配 q8r/q6r/nf4b/pair-VQ 等编解码器，主干层保持高精度；配套提供量化、校准、打包与自检脚本。运行依赖 PreonStar 引擎加载，官方发布基于 Qwen4-35B-A3B 的多个权重包。README 声明其为有损量化，目前仅支持两种模型架构，速度数据来自解锁 40 CU 的改装板卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按路由质量与敏感度用背包算法为每个 MoE 专家分配编解码器（q8r→pv2 梯度）
- 35B-A3B MoE 以 11.81 GiB 驻留单块 BC-250，支持 MTP 草稿解码
- 量化器逐结果比对 BF16 权重，检测并重算 BROKEN 结果
- 发布 8 个 BCQ 权重包，均可经 PreonStar 运行

## 适用场景

- 在单块 AMD BC-250 上本地运行 35B 级 MoE 模型
- 用自己的 BF16 基座模型按 v4 流水线自制 BCQ 权重包
- 为微调模型打量化包并评估与 BF16 的 KL 偏差

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **Not a GGUF.** BCQ is a mixed-codec weight format for the AMD BC-250
> L12: is the only engine that loads it. Built for developers who want 35B-class
> L29: BCQ spends bits where they lower KL divergence: each MoE expert gets a codec
> L111: Published BCQ packs, all runnable in PreonStar:

## 星数曲线

```mermaid
xychart-beta
    title "Trecto34/bcq-quant 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2027-01-01 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9c89bece7b8e` · [字段定义](../../DATASET.md)*
