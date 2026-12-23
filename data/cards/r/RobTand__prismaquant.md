# RobTand/prismaquant

⭐ 108 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/RobTand/prismaquant) · 个人维护

**给 LLM 做混合精度量化的工具链，产出可在 vLLM 上部署的模型**

PrismaQuant 是一个 LLM 量化工具，用 PACT v2 速率-失真分配方法替代逐层手工精度启发式：对每个 Linear 层与 MoE 栈在 NVFP4、FP8、BF16 三种格式间求解精确的多约束前沿（线字节、常驻显存、核混合开销），求解器为 Rust 实现的 pact-solve-rs，发布前用 held-out 全词表 vLLM KL 门禁。产物通过 compressed-tensors 或 Tessera 容器在未分叉 vLLM 上服务；覆盖 Qwen、GLM、DeepSeek、MiniMax 等多个模型 profile，另在 Hugging Face 发布约 40 万下载量的量化产物。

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

- PACT v2 五阶段 fail-closed 流水线：敏感性探测、物理定价、精确求解、真实 KL 筛选、shipcard 封存
- 14 个 Rust crates 实现搜索/定价/I/O 热路径，pact-solve-rs 禁用 unsafe
- 支持 compressed-tensors（NVFP4/FP8/BF16）与 Tessera trellis 两种服务容器
- 首类支持 Qwen/LFM/GLM/Tencent Hy3/DeepSeek/Gemma/MiniMax 等模型的 profile 注册

## 适用场景

- 把大模型量化到 4–6 bpp 并在 vLLM 上部署服务
- 在显存受限设备上按 wire/VRAM/延迟约束求解精度分配
- 为新增模型架构注册量化 profile 并做导出前 KL 门禁

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Mixed-precision LLM quantization with PACT v2 rate-distortion allocation across NVFP4, FP8, and BF16 — shipping ar
> L41: Mixed-precision quantization has two orthogonal parts: **local rounding** (given a fixed format, how to encode one 

## 星数曲线

```mermaid
xychart-beta
    title "RobTand/prismaquant 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-12-10 105 → 2026-12-23 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bbd2af108b00` · [字段定义](../../DATASET.md)*
