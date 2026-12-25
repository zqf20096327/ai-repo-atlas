# ncdrone/rlx

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ncdrone/rlx) · 个人维护

**面向 DGX Spark 的 Rust+CUDA 微调与推理引擎**

以 Rust 与 CUDA 编写的引擎，在 NVIDIA GB10（DGX Spark，单机或双机）上运行大语言模型并对已量化权重直接做 LoRA/QLoRA 微调。支持 Qwen3 dense、Inkling 2 Mini、GLM-5.3-Flash、DeepSeek-V4-Flash 等模型，记录每 token 焦耳与每正确答案瓦时能耗并附带速度与精度报告。提供 OpenAI 兼容 chat-completions 服务、CLI、CPU 参考后端（f32/f64）用于校验 GPU 输出；GPU 内核仅针对 sm_87 与 sm_121a 架构编译，README 明示不做超出该范围的支持声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 在 4-bit 量化权重上直接训练 LoRA/QLoRA 适配器，支持适配器热切换、堆叠与合并
- 报告能耗指标：每 token 焦耳与每正确答案瓦时，与速度和精度并列输出
- 双机经 TCP 连接训练大模型，RDMA（RoCE/InfiniBand）为可选传输
- CPU 参考后端以 f32/f64 计算用于校验 GPU 输出，同一训练可复现至字节一致

## 适用场景

- 在一台或两台 DGX Spark 上对开源模型做 LoRA 微调
- 以低延迟本地运行量化大模型并输出 OpenAI 兼容接口
- 度量模型训练与推理的能耗与速度数据

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: RLX is an engine, written in Rust and CUDA, that runs large language models with the lowest latency and the highest 
> L4: given chip allows. It starts on NVIDIA's GB10 (the DGX Spark, one box or two boxes joined by a cable) and can also f
> L126: 4. Serve a model, and RLX against vLLM and llama.cpp, measured: docs/inference.md.

## 星数曲线

```mermaid
xychart-beta
    title "ncdrone/rlx 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-05 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a11972f9a10f` · [字段定义](../../DATASET.md)*
