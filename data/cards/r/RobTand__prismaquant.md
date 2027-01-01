# RobTand/prismaquant

⭐ 109 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**LLM 混合精度量化工具：在原生 vLLM 上按层分配 FP4/FP8/BF16**

面向 LLM 部署者的混合精度量化工具链：用 PACT v2 以全模型 KL 敏感度探测、精确字节数与显存核算替代逐层手工精度启发式，由 Rust 求解器 pact-solve-rs 做多约束求解，产出 compressed-tensors 格式检查点，可直接在未分叉的 vLLM 中以 --quantization compressed-tensors 加载。另含 PQX/URTQ trellis 格式通道（CUDA 与 ROCm）、GGUF 通道（已声明弃用），并支持 Qwen、GLM、DeepSeek 等多个架构 profile。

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

- PACT v2 五阶段求解：敏感度探测、物理定价、多约束优化、代理生成、真实 KL 筛选
- compressed-tensors 检查点在原生 vLLM 直接加载，支持 NVFP4/FP8_DYNAMIC/BF16
- PQX/URTQ trellis 通道支持 1.0–8.0 bpw 连续码率，覆盖 CUDA 与 ROCm
- Rust 引擎（pact-solve-rs、pq-shipcard-rs）与 Bazel CI 构建

## 适用场景

- 把已发布的量化检查点用 vLLM 起服务
- 对自有模型跑量化流水线并按设备平台分层导出格式
- 在 Blackwell/fp8/a16 平台档位上为具体 GPU 选检查点与精度菜单

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization (PQ) with PACT v2 rate-distortion allocation — serving `compressed-tensors` nativ
> L75: |**`compressed-tensors`**|Production (`main`)|Stock unforked vLLM (`--quantization compressed-tensors`)|Native `NVF
> L107: Requires **Python >= 3.12**. Optional extras: `pip install -e '.[serve]'` (vLLM), `'.[task-suite]'` (`lm-eval`), `

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-28", "2027-01-01"]
    y-axis "stars" 104 --> 110
    line [105, 106, 107, 108, 109, 109]
```

2026-12-10 105 → 2027-01-01 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6cdcec41a016` · [字段定义](../../DATASET.md)*
