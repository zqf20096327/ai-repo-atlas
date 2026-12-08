# vikzzY2K/entrolut

⭐ 4 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/vikzzY2K/entrolut) · 个人维护

**亚1-bit熵编码 LLM 权重格式与融合 CUDA GEMV 推理引擎**

EntroLUT 提供一种亚 1-bit 训练后压缩格式（.elut）和融合 CUDA GEMV 推理内核，将约 51 GiB BF16 的 Qwen3.8-27B 权重压缩到 2.37 GiB（0.8355 BPW），在 48 GB L40S 上以约 6 GiB 活跃显存运行端到端解码。技术机制包括 Huffman 查找表解码、Block Hadamard 旋转、GPTQ/全 Hessian Cholesky SVD、INT8 SVD 分解、MTP 与 n-gram 投机解码。限制：当前 PPL 下多步推理指标仍低，规划中的五级量化和 ARM CPU 后端尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .elut 亚 1-bit 权重格式，硬件无关 16 字节对齐二进制布局，加载时从 2 KB 规范 LUT 派生解码表
- 单 launch 融合 CUDA GEMV 内核，支持 B=1..5 批次，CUDA Graph 加速
- 原生 MTP（k=4）与 n-gram 投机解码支持
- CLI 提供 info/convert/bench 三个子命令

## 适用场景

- 在 24-48 GB 显存显卡上运行 27B 级 LLM 权重
- 对 LLM 线性层做亚 1-bit 压缩与基准测试
- 研究极端量化下的解码内核性能

## 场景标签

`模型量化` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: EntroLUT is a sub-1-bit post-training compression format (`.elut`) and fused CUDA GEMV inference engine for large la
> L13: - End-to-end decode on L40S: `69.73 tok/s` unspeculated (`B=1`, CUDA Graph) and `212.62 tok/s` peak (`199.2 tok/s` 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1df54e5cb489` · [字段定义](../../DATASET.md)*
