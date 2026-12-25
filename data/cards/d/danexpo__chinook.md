# danexpo/chinook

⭐ 22 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/danexpo/chinook) · 个人维护

**面向旧款 NVIDIA/AMD 显卡的推测解码 LLM 推理引擎**

以 llama-server 兼容替换形式提供的本地 LLM 推理引擎：读取标准 GGUF 文件，内置推测解码（MTP、6-gram lookup、符号重构草稿）与手写 CUDA/HIP 内核，README 称在 Tesla V100、RX 6900 XT、GTX 1080 Ti 等旧卡上获得无损贪心输出。提供 OpenAI/Anthropic 兼容 API、LoRA 加载、多槽并发服务、双卡张量/专家并行、NVMe 重启持久化与 host-RAM 视觉编码缓存。硬件支持以表格列明 Verified 与 Experimental 两级状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 llama-server 的 OpenAI/Anthropic API 与 GGUF/LoRA 加载
- 内置 MTP、6-gram lookup、符号重构与 DFlash2 多种推测解码机制
- 同一代码库覆盖 NVIDIA Volta/Pascal 与 AMD RDNA2/3/4
- 多槽并发、1M 级上下文槽位与 NVMe 冷重启恢复

## 适用场景

- 在二手 V100 / RX 6900 XT 上本地跑 Qwen、Gemma 等 GGUF 模型
- 为本地编码 agent 提供多槽并发推理服务端
- 双卡组机跑超模型权重的 MoE 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12:  A drop-in <code>llama-server</code> replacement for standard GGUF models supporting zero-flag auto-configuration, 
> L24: Older workhorse GPUs like used **Tesla V100 32GB** and **Radeon RX 6900 XT 16GB** cards still pack serious memory b
> L31: ## Supported Hardware

## 星数曲线

```mermaid
xychart-beta
    title "danexpo/chinook 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 23
    line [4, 10, 12, 14, 15, 16, 17, 19, 20, 21, 22]
```

2026-12-07 4 → 2026-12-25 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9ccbf05ec796` · [字段定义](../../DATASET.md)*
