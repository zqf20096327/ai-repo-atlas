# RobTand/prismaquant

⭐ 106 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**LLM 混合精度量化工具：自动分配 NVFP4/FP8/BF16 精度并在 vLLM 上部署**

面向大语言模型的混合精度量化工具链，用 PACT v2 速率-失真求解器替代逐层手工精度启发式：先以 KL-Fisher 探针测得各 Linear/MoE 栈的敏感性，再由 Rust 求解器 pact-solve-rs 在精确字节数、显存与延迟约束下做多约束精确搜索，最终以留出集上的完整词表 vLLM KL 选型并封存 shipcard。产物经 compressed-tensors 或 Tessera 容器在未分叉 vLLM 上服务，覆盖 Qwen/GLM/DeepSeek 等多个模型族 profile。要求 Python ≥3.12，GPU 服务为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PACT v2 五阶段流水线：探针、物理定价、精确求解、服务端 KL 门控、封存 shipcard
- Rust 引擎（14 个 crates）实现搜索/定价/I/O，禁用 unsafe 代码
- 支持 NVFP4、FP8_DYNAMIC、BF16 等 3 精度家族的精确多约束前沿分配
- 提供 compressed-tensors 与 Tessera 两种输出容器，配 platform tiers 适配 Blackwell/FP8/A16 平台

## 适用场景

- 在显存受限设备上为 MoE 大模型自动寻找低比特混合精度配置
- 为已部署的 vLLM 服务生成符合延迟/显存 SLO 的量化检查点
- 复用已有探针/成本产物对新模型做独立重分配

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization with PACT v2 rate-distortion allocation across NVFP4, FP8, and BF16 — shipping ar
> L41: Mixed-precision quantization has two orthogonal parts: **local rounding** (given a fixed format, how to encode one 
> L91: Requires **Python >= 3.12**. Optional extras: `pip install -e '.[serve]'` (vLLM), `'.[task-suite]'` (`lm-eval`), `'

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 104 --> 107
    line [105, 106, 106]
```

2026-12-10 105 → 2026-12-13 106（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b4b75c061a3a` · [字段定义](../../DATASET.md)*
