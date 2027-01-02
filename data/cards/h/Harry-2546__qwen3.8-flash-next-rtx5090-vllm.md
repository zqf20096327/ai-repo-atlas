# Harry-2546/qwen3.8-flash-next-rtx5090-vllm

⭐ 21 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Harry-2546/qwen3.8-flash-next-rtx5090-vllm) · 个人维护

**在 4×RTX 5090 上用 vLLM 服务 Qwen3.8-Flash-Next 的逐参数配方与基准**

记录在四张消费级 Blackwell 显卡（纯 PCIe、TP4）上以 524K 上下文服务 Qwen3.8-Flash-Next 的完整方案：提供启动脚本、补丁构建脚本、每个 flag 背后的理由与实测数据，覆盖 MTP 投机解码、FlashInfer PCIe IPC all-reduce、自写 Triton/CUDA 内核、KV 缓存分层到主存等改动，并附 GSM8K/BFCL/IFEval/needle 质量门与可复现的测试脚本。面向需要在本地多卡环境部署与调优该模型推理服务的运维与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 serve.sh 启动脚本与 build_patches.sh 补丁构建流程，可复现发布版本实测数字
- 524K 上下文（YaRN ×2），GPU fp8 KV 池加 56GB 主存 KV 分层
- 逐 flag 记录理由与测量方法，含 73 个补丁文件的三方合并升级流程
- 附带 bench/ 下的速度测试脚本与 dated 优化时间线（JOURNEY.md）

## 适用场景

- 在多张消费级 GPU 上部署长上下文 LLM 推理服务
- 参照逐 flag 配方调优 vLLM 服务参数
- 复现或校验公开的推理吞吐与质量基准数字

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: How we serve Qwen3.8-Flash-Next (NVFP4 checkpoint, BF16 vision tower) on four consumer Blackwell cards over plain PC
> L73: |Engine|upstream vLLM nightly `c389fd6fa` (2026-12-23), unmodified image, 73 patched or added files mounted read-on
> L92: 1. **Use upstream vLLM and mount the few unmerged fixes you need over an unmodified image.** Each patch stays a sep

## 星数曲线

```mermaid
xychart-beta
    title "Harry-2546/qwen3.8-flash-next-rtx5090-vllm 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 7 --> 22
    line [8, 12, 19, 21, 21]
```

2026-12-26 8 → 2027-01-02 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d0555214694a` · [字段定义](../../DATASET.md)*
