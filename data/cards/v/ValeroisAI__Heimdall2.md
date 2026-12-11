# ValeroisAI/Heimdall2

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ValeroisAI/Heimdall2) · [官网](https://valerois.com) · 个人维护

**让长上下文 LLM 跑在单张消费级 GPU 上的研究代码**

包含两条研究线：Bifrost 将已有模型的多数注意力层转换为固定大小记忆（无需重训、仅训练每层约 8 个小张量），并附带 16 文件的 llama.cpp 补丁与 OpenAI 兼容服务器；Heimdall-Bit 从零训练带 1-bit 前馈层的混合架构模型。README 给出在单张 RX 9070 XT（16 GB）上的缓存占用、速度、困惑度与 pass-key 检索测量数据，并声明样本量小、部分指标未达 parity。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Bifrost 将 128K 上下文的 KV 缓存从 8.0 GB 降至 2.5 GB（按计算）
- 16 文件 llama.cpp 补丁（Vulkan、CUDA/HIP）与 OpenAI 兼容推理服务器
- 1-bit/1.58-bit 潜变量-free 训练引擎与 Triton int8/低位内核
- 逐层训练引擎按 GPU 峰值估计序列长度并支持断点续训

## 适用场景

- 在 16 GB 消费级 GPU 上运行长上下文模型推理
- 研究注意力层到固定大小记忆的转换方法
- 复现 1-bit 前馈层从零训练实验

## 场景标签

`推理引擎` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Long-context language models on one consumer GPU.
> L12: **The problem:** a Transformer keeps a key and a value for every token it has read, so on a 16 GB GPU a long contex
> L18: - **Runs where you already run models:** a 16-file llama.cpp patch (Vulkan, CUDA/HIP) and an OpenAI-compatible serv

## 星数曲线

```mermaid
xychart-beta
    title "ValeroisAI/Heimdall2 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `bfad74572e18` · [字段定义](../../DATASET.md)*
