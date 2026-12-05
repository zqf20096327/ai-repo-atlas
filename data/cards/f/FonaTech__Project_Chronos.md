# FonaTech/Project_Chronos

⭐ 209 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/FonaTech/Project_Chronos) · 个人维护 · 中文 README

**面向 SSD+DRAM 混合推理的 MoE 训练与运行栈**

Project Chronos 是一个面向 SSD+DRAM 混合存储环境的 MoE 模型栈，包含训练管线与推理运行时：通过 prefill 阶段批量预加载预测专家、专家级 CUDA Event 同步替代全局同步，缓解解码期从 SSD 加载专家权重导致的停顿。v3 内核采用循环深度结构（物理层复用为虚拟层）与自推测解码，支持 MLA/SWA 混合注意力、int8 KV 缓存、懒加载专家与 LRU 驻留策略，提供 Torch 与 MLX 双后端、chronos serve（Ollama/OpenAI 协议）、Web UI 与 50M en→zh 翻译示例。标注为实验性项目；推测解码在该规模实测不提速，默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- prefill 阶段预测并批量加载专家，专家级事件同步（M3）
- 循环深度 MoE 内核与自推测解码（Torch/MLX 双后端共享算法）
- chronos serve 提供 Ollama/OpenAI 协议服务，Web UI 含分词器与推理页
- 懒专家加载、ram_budget_mb/max_resident_experts 内存上限与 LRU 驻留策略

## 适用场景

- 在消费级硬件上用 SSD+DRAM 跑 MoE 模型推理
- 训练小型 MoE 模型并做循环深度消融实验
- 通过 Ollama/OpenAI 协议对外提供模型服务
- 中英翻译等小规模任务的端到端训练示例

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A storage-aware MoE stack built for SSD+DRAM hybrid inference, with a full six-stage training pipeline.**
> L40: Mainstream MoE models such as Mixtral, DeepSeek-MoE, and Qwen-MoE make routing decisions **at decode time, token by
> L109: |`chronos serve`|Ollama/OpenAI protocol server on the native runtime (see below)|

## 星数曲线

```mermaid
xychart-beta
    title "FonaTech/Project_Chronos 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-25", "2026-11-28", "2026-12-05"]
    y-axis "stars" 205 --> 210
    line [206, 207, 208, 209, 209]
```

2026-11-02 206 → 2026-12-05 209（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5b2b50e2ca43` · [字段定义](../../DATASET.md)*
