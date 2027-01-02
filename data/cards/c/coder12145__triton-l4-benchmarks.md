# coder12145/triton-l4-benchmarks

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-26 · [GitHub](https://github.com/coder12145/triton-l4-benchmarks) · 个人维护

**面向 GPU 工程师的 7 个 Triton 融合 LLM 算子及其 L4 基准测试集**

提供 7 个面向 LLM 工作负载的 OpenAI Triton 融合算子实现（SwiGLU、RMSNorm、RoPE、Cross-Entropy、Linear+CE 等，含前向/反向），附在 NVIDIA L4 GPU 上的基准脚本：与 Eager PyTorch 和 torch.compile 对比延迟，输出 Roofline 带宽、CUDA-Graph L2 缓存断崖扫描、128K 词表 VRAM 分析与 Llama-3-8B 解码器层端到端基准，并运行 20 项数值一致性/梯度检查。通过 Colab notebook 或 Linux CLI 运行，依赖 CUDA GPU 与 PyTorch/Triton。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个融合算子含 Fwd+Bwd 实现，20/20 数值一致性与梯度检查
- Roofline GB/s 与 CUDA-Graph L2 缓存断崖扫描基准
- Chunked Linear+CE 报告 O(1) 额外 VRAM（128K 词表）
- 端到端 Llama-3-8B 解码器层延迟基准

## 适用场景

- 在 L4/T4/A100 上复现并测量 Triton 融合算子性能
- 为 LLM 训练中的 Cross-Entropy 显存优化选择分块策略
- 对比 Eager、torch.compile 与手写 Triton kernel 的带宽利用率

## 场景标签

 · 领域:GPU 计算/LLM 性能基准

## 证据(README 行号)

> L8: Production-style fused **OpenAI Triton** kernels for modern LLM workloads (Llama-3-8B, Qwen-2.5-7B, Mistral), benchm
> L20: ## Included Fused Kernels
> L125: ### Option 2: CLI (Linux / CUDA)

## 星数曲线

```mermaid
xychart-beta
    title "coder12145/triton-l4-benchmarks 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2c90969f9b78` · [字段定义](../../DATASET.md)*
