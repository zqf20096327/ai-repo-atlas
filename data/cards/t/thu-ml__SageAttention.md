# thu-ml/SageAttention

⭐ 4,030 · Cuda · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/thu-ml/SageAttention) · [官网](https://arxiv.org/abs/2410.02367) · 组织维护

**为 LLM 与图像/视频模型提供量化 Attention 推理加速内核**

SageAttention 系列的官方实现仓库，提供 SageAttention、SageAttention2、SageAttention2++ 与 SageAttention3 的内核代码：对 QK^T 做 INT8 量化平滑、对 PV 做 FP8/FP16 量化，支持 Triton 与 CUDA 后端、可变序列长度、group-query attention 与 torch.compile/distributed 推理。通过替换 scaled_dot_product_attention 即可接入现有模型，附带 CogVideoX 等 example 与 benchmark 脚本。针对 Ampere、Ada、Hopper、Blackwell GPU 提供优化内核，不同架构对应不同 CUDA 版本要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 sageattn 自动按 GPU 选择最优内核的即插即用 API
- 支持 INT8/FP8 量化、变长序列与 group-query attention
- 提供 CogVideoX 等端到端示例与内核 benchmark 脚本
- 覆盖 Ampere、Ada、Hopper、Blackwell 四代 GPU 架构

## 适用场景

- 替换 DiT 模型中的 attention 以加速图像/视频生成推理
- 为 LLM 推理降低 attention 计算耗时
- 对不同内核做速度与精度基准测试

## 场景标签

`视频生成` `模型量化` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: This repository provides the official implementation of SageAttention, SageAttention2, and SageAttention2++, which a
> L64: + `python>=3.9` , `torch>=2.3.0` , `triton>=3.0.0`
> L100: from sageattention import sageattn

## 星数曲线

```mermaid
xychart-beta
    title "thu-ml/SageAttention 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3969 --> 4035
    line [3984, 3985, 3974, 4001, 4004, 4006, 4007, 4009, 4011, 4012, 4013, 4015, 4014, 4016, 4017, 4019, 4020, 4023, 4025, 4026, 4027, 4029, 4028, 4029, 4030]
```

2026-11-01 3,984 → 2026-12-04 4,030（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d605a8ecad3f` · [字段定义](../../DATASET.md)*
