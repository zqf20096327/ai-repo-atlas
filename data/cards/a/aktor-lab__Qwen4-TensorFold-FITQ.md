# aktor-lab/Qwen4-TensorFold-FITQ

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ) · [官网](https://aktorlab.com) · 组织维护

**Qwen4-35B FITQ 量化权重与 TensorFold 服务化实测配方**

收录 Qwen4-35B-A3B 的 FITQ（trellis）量化包与配套推测解码 drafter，按 bpw 分为多档，提供各档相对 BF16 的 KL/top-1/PPL 评测数据、在 RTX PRO 6000/5090 与 DGX Spark 上的吞吐实测及服务器凭据回链。给出按显存选档建议、必需的模型文件夹结构、校验方法与 Quick start：从源码构建固定提交的 TensorFold 引擎（Zig + CUDA 13.x）。部分 bpw 档位尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 档 bpw 量化包，附 SHA-256 与评测凭据回链
- RTX PRO 6000 / RTX 5090 / DGX Spark GB10 分卡实测吞吐数据
- FITQ-6 DFlash2 推测解码 drafter，输出与 plain greedy 逐 token 一致
- 按显存（24/32/96/128 GB）选档对照表与必需文件清单

## 适用场景

- 在 Blackwell 显卡或 DGX Spark 上本地部署 Qwen4-35B-A3B
- 按显存容量选择合适的量化档位
- 需要推测解码加速且保持逐 token 一致输出的推理部署
- 查阅带凭据的量化精度与吞吐基准数据

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Verified FITQ (trellis) quantizations of `Qwen/Qwen4-35B-A3B` for NVIDIA Blackwell, served by TensorFold with an o
> L131: # 1. Engine (pinned): Zig 0.17.0 + CUDA 13.x. Run the build line for your card.
> L133: git clone -b qwen4-fitq https://github.com/aktor-lab/TensorFold && cd TensorFold && git checkout 76055ac6e318e0d63

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-TensorFold-FITQ 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 89
    line [3, 4, 8, 49, 73, 82, 81, 81]
```

2026-12-06 3 → 2026-12-17 81（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0161212cd680` · [字段定义](../../DATASET.md)*
