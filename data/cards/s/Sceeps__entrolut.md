# Sceeps/entrolut

⭐ 4 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Sceeps/entrolut) · 个人维护

**为 LLM 提供亚 1-bit 压缩格式与 CUDA GEMV 推理引擎**

EntroLUT 提供训练后压缩格式 .elut 与融合 CUDA GEMV 推理引擎：把 Qwen3.8-27B 的 400 个线性层压缩到 0.8355 bits/weight（2.37 GiB），通过 2 KB 解码查找表、Huffman 解码与 INT8 SVD 实现单次启动内核解码，支持 MTP 与 n-gram 投机解码；README 还记录量化实验技术细节与当前质量限制（多步推理能力低）。安装用 pip install -e .，通过 cli.py 执行 info/convert/bench。测试覆盖 SM 8.0/8.9/9.0（A100/L40S/H100）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 亚 1-bit 权重格式 .elut：硬件无关、16 字节对齐的二进制布局
- 融合 CUDA GEMV 内核，支持 CUDA Graphs 与 MTP/n-gram 投机解码
- cli.py 提供 info/convert/bench 三个子命令
- 量化管线含 Block Hadamard 旋转、Full-Hessian GPTQ 与 INT8 SVD

## 适用场景

- 在 48 GB 显存内加载并运行 24B 参数级的压缩模型
- 将自有 LLM 权重转换为 .elut 并测试内核与端到端解码速度
- 复现或延伸实验记录中的量化与蒸馏流程

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: EntroLUT is a sub-1-bit post-training compression format (`.elut`) and fused CUDA GEMV inference engine for large la
> L10: - Kernel speed on NVIDIA L40S (cold L2, 128 MiB flush): up to `7.65x` faster than cuBLAS BF16 and `4.90x` faster th
> L83: pip install -e .

## 星数曲线

```mermaid
xychart-beta
    title "Sceeps/entrolut 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1b34a1bd574d` · [字段定义](../../DATASET.md)*
