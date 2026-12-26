# danexpo/chinook

⭐ 22 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/danexpo/chinook) · 个人维护

**面向旧款 NVIDIA/AMD GPU 的投机解码 LLM 推理引擎**

llama-server 的 drop-in 替代引擎，读取标准 GGUF 模型文件，提供 OpenAI 与 Anthropic 兼容 API、Jinja 工具调用、LoRA 加载与多槽位并发服务。内置投机解码（MTP、6-gram lookup、符号重构草稿、DFlash2）与手写 CUDA/ROCm HIP 内核，针对 Tesla V100（sm_70）、Pascal（sm_61）与 RX 6900 XT（gfx1030）调优，另有实验性编译路径覆盖 Turing/Ampere/Ada 与 RDNA3/4。安装通过 tools/install.sh 按 GPU 架构编译，需 CUDA 12.x 或 ROCm 7.2+ 工具链。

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

- Drop-in llama-server 替代，兼容 OpenAI/Anthropic API 与标准 GGUF
- 内置投机解码：MTP、6-gram lookup、符号重构、DFlash2 块草稿
- 统一代码库覆盖 NVIDIA Volta/Pascal 与 AMD RDNA2，双 GPU 并行与多节点分阶段
- 多槽位服务、最高 1M 上下文/槽位、主机内存提示恢复与 NVMe 持久化

## 适用场景

- 在二手 V100 或 RX 6900 XT 上本地运行 MoE 与稠密 GGUF 模型
- 为编码 agent 提供多用户并发推理服务
- 用一套部署同时管理 NVIDIA 与 AMD GPU 推理节点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12:  A drop-in <code>llama-server</code> replacement for standard GGUF models supporting zero-flag auto-configuration, 
> L24: Older workhorse GPUs like used **Tesla V100 32GB** and **Radeon RX 6900 XT 16GB** cards still pack serious memory b
> L26: - **Drop-in `llama-server` replacement:** Speaks the same OpenAI and Anthropic APIs with Jinja tool calling, load-t

## 星数曲线

```mermaid
xychart-beta
    title "danexpo/chinook 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 23
    line [4, 10, 12, 14, 15, 16, 17, 19, 20, 21, 22, 22]
```

2026-12-07 4 → 2026-12-26 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1a8b226bb987` · [字段定义](../../DATASET.md)*
