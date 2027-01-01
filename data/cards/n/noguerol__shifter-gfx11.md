# noguerol/shifter-gfx11

⭐ 3 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/noguerol/shifter-gfx11) · [官网](https://off.engineering) · 个人维护

**在 AMD RDNA3/3.5 APU 上本地运行 Qwen4-35B-A3B 的 Vulkan 推理运行时**

busterwood/shifter-780m 的 fork，为统一内存 AMD APU（HX 370/Radeon 890M、Strix Halo 8060S）提供纯 Vulkan 的 Qwen4-35B-A3B 推理运行时，不依赖 ROCm/HIP/CUDA。支持 Q2-PRO 2.0 bpw 量化 checkpoint、稀疏分页 Q4 KV 长上下文（单槽最高 256K、32 GB 下 4×192K 多槽）、连续批处理与投机验证，暴露 OpenAI 兼容 /v1/chat/completions 端点。限 Linux+Mesa RADV，实用内存下限 24 GB，checkpoint 仅可由本运行时加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Vulkan 实现，无 ROCm/HIP/CUDA 依赖
- 32 GB 内存验证 4×192K 多槽长上下文
- OpenAI 兼容 /v1/chat/completions 服务端点
- 附带 BF16→EXL3 可复现量化流水线工具

## 适用场景

- 在 HX 370 / Radeon 890M APU 上本地运行 Qwen4 编码 agent
- 用统一内存跑多槽并发长上下文推理会话
- 在 35 W 功耗预算下获得本地 LLM 服务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Pure-Vulkan fork of `busterwood/shifter-780m` for **Qwen4-35B-A3B coding agents** on unified-memory AMD APUs. No ROC
> L67: Profiles: 32 GB → `--capacity 196608` + `CTX=196608` (4×192K); 24 GB cap-sim → `HX_MEM_BUDGET_MIB=20480`; 16 GB cap

## 星数曲线

```mermaid
xychart-beta
    title "noguerol/shifter-gfx11 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e63047b2dce8` · [字段定义](../../DATASET.md)*
