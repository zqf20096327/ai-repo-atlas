# MrLordCat/llama.cpp-rdna-lab

⭐ 11 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MrLordCat/llama.cpp-rdna-lab) · 个人维护

**面向 AMD RDNA4 显卡的 llama.cpp 分支：在 16GB 显存上跑长上下文 LLM**

llama.cpp 的一个分支，针对配备 16 GB 显存的 AMD Radeon RX 9000（RDNA4）显卡，在 ROCm 与 Vulkan 后端上运行，面向长上下文场景（仓库级内容、agent 会话、工具输出）。关键机制包括：KV 缓存与 MoE 专家可驻留 RAM 或 NVMe、8 位 KV 缓存、稀疏注意力读取长 prompt、双卡协同处理稠密模型每一层、MTP 自带 draft head 的推测解码与 ngram 草稿。提供 serve.ps1/serve.sh 按机器规格自动决定权重、KV 与专家的存放位置并启动服务器。单卡可运行 475K 上下文。上游 llama.cpp 同样能跑这些卡且更易安装，该分支定位为长上下文与超显存模型场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KV 缓存与 MoE 专家可存放于 RAM 或 NVMe，上下文可远超显存容量（单卡 475K tokens）
- ROCm 与 Vulkan 双后端的 8 位 KV 缓存（f8_e4m3）
- MTP draft head 与文本自猜测（ngram）推测解码，双卡每层并行计算稠密模型
- serve.ps1/serve.sh 按本机显存/内存自动分配权重、KV 与专家位置

## 适用场景

- 在消费级 RDNA4 显卡上本地运行超过显存容量的大模型
- 为编程 agent 提供长上下文会话（整仓库读取、工具调用）
- 长文档/仓库的快速 prompt 处理与缓存复用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A fork of llama.cpp for **AMD Radeon RX 9000 (RDNA4) cards with 16 GB**, on ROCm and Vulkan.
> L19: - **Contexts far larger than the VRAM.** The KV cache and the experts of MoE models can live in RAM or come from th
> L40: LM Studio, Ollama and upstream llama.cpp run these cards too and are easier to install. This fork is for long conte

## 星数曲线

```mermaid
xychart-beta
    title "MrLordCat/llama.cpp-rdna-lab 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d47035a98661` · [字段定义](../../DATASET.md)*
