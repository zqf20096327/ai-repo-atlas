# aaalll12322/ComfyUI-MiniMaxH3-SolAttn-V100

⭐ 36 · C++ · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/aaalll12322/ComfyUI-MiniMaxH3-SolAttn-V100) · 个人维护 · 中文 README

**在 V100 上稀疏加速 MiniMax H3 的 ComfyUI 节点**

ComfyUI 自定义节点，针对 MiniMax H3 模型在 V100（sm_70）上的两个问题：attention 耗时占比约 79%，以及 fp16 计算 NaN。提供两个互斥节点：Sol-Attn（keep-or-drop 阈值路由，无需训练/LoRA）与 SLA Top-K（需配 lightx2v SLA LoRA）。内嵌 FP16Safe（prescale + 熔断 + fp32 兜底），附预编译 CUDA kernel 二进制（Windows/Linux, Python 3.12），其他 Python 版本需自行编译。仅验证 V100 + Python 3.12，依赖含 H3 支持的 ComfyUI（PR #15224）。README 声明由 AI 辅助开发、MIT 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- Sol-Attn 阈值路由节点：无需训练、无需配套 LoRA，直接替换原节点
- SLA Top-K 节点：top-K 块稀疏，需配 Minimax-h3-Turbo-SLA LoRA（4 步蒸馏）
- 内嵌 FP16Safe（prescale /16 + isfinite 熔断 + fp32 重跑兜底）
- 附 kernel 加速验证脚本与 ncu 优化说明

## 适用场景

- 在 V100 上生成 MiniMax H3 视频，缩短每步采样时间
- 避免 H3 fp16 激活峰值导致的 NaN
- 配合 SLA LoRA 做长序列低密度稀疏推理

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **MiniMax H3 在 V100（sm_70）上的注意力稀疏加速 · ComfyUI 自定义节点 · `v1.3.0`**
> L21: - **Sol-Attn (V100)**：阈值路由（keep-or-drop），**无需训练、无需配套 LoRA**，直接替换原节点即用。
> L57: 依赖：ComfyUI（含 `comfy/ldm/minimax`，PR #15224）｜ NVIDIA **V100（sm_70）**，其他架构启动报错 ｜ **无额外 Python 包、无额外插件**（FP16Safe 内嵌在 

## 星数曲线

```mermaid
xychart-beta
    title "aaalll12322/ComfyUI-MiniMaxH3-SolAttn-V100 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-19", "2026-11-27", "2026-12-10"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-11 33 → 2026-12-10 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b79f9e3d9d91` · [字段定义](../../DATASET.md)*
