# tsuyu122/usaf

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tsuyu122/usaf) · 个人维护

**消费级 GPU 上的 MoE 模型稀疏微调训练工具**

面向 Mixture-of-Experts 模型的稀疏微调原型：初始按梯度幅值选取 0.5% 专家权重激活位，用 SparseAdam 更新专家并同步训练路由器，每 50 步执行 RigL 式重选；基座权重以分组 4-bit 量化存储，可训练层在内存保留 fp16 副本。以 pip 安装的 usaf CLI 提供量化、训练、导出 HF 权重的完整流程。README 自述为 alpha 研究原型，完整规模运行仅覆盖 Qwen3-MoE，其余家族仅在小规模随机模型上验证，且尚无对照基线比较。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 0.5% 稀疏专家更新 + 路由器协同训练 + RigL 动态重选
- 4-bit 分组量化基座 + fp16 常驻缓存降低显存占用
- 支持 DirectML（AMD/Windows）与 CUDA 单卡后端，CPU 自动回退
- 覆盖 Qwen3-MoE、Mixtral、OLMoE、DeepSeek-V3、GraniteMoe 家族

## 适用场景

- 在 12 GB 级消费显卡上微调 30B MoE 模型
- 对 MoE 专家权重做 4-bit 量化后训练并导出 HF 权重
- 用 --selection random/none 与 LoRA 基线脚本做对照实验

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Experimental sparse fine-tuning prototype for Mixture-of-Experts (MoE) models on consumer hardware.
> L13: - **Sparse expert updates (0.5% active):** an initial importance pass selects the highest-gradient-magnitude positi

## 星数曲线

```mermaid
xychart-beta
    title "tsuyu122/usaf 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d030b49e379b` · [字段定义](../../DATASET.md)*
