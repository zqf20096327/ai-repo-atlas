# danexpo/chinook

⭐ 20 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/danexpo/chinook) · 个人维护

**面向 V100/RX 6900 XT 的投机解码 LLM 推理引擎**

针对二手 Tesla V100（CUDA sm_70）与 Radeon RX 6900 XT（ROCm HIP gfx1030）的推理引擎，兼容 llama-server 接口，直接读取标准 GGUF 文件，零转换运行 Qwen、Gemma、GLM 等多类模型。机制上内置投机解码（MTP、6-gram lookup、DFlash2 block drafting），支持单卡、双卡张量/专家并行与多节点分段，声称与 stock llama.cpp 100% greedy 一致。多用户场景提供多 slot 服务、host-RAM 状态快照与 CPU 视觉编码。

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

- drop-in llama-server 替代，读取标准 GGUF 并自动分发模型
- 内置投机解码：bundled MTP、6-gram lookup、Q8 DFlash2
- 单一代码库覆盖 NVIDIA Volta/Pascal 与 AMD RDNA2
- 多 slot 服务、host-RAM 提示恢复与 CPU 视觉（0 GiB VRAM mmproj）

## 适用场景

- 在 V100/RX 6900 XT 上本地运行 GGUF 大模型
- 为多用户或 coding-agent 工作负载提供本地推理端点
- 混合 NVIDIA/AMD 显卡机器共用一个本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12:  A drop-in <code>llama-server</code> replacement for standard GGUF models supporting zero-flag auto-configuration, 
> L25: - **Drop-in `llama-server` replacement:** Speaks the same OpenAI and Anthropic APIs with Jinja tool calling and mul
> L28: - **One unified codebase across NVIDIA and AMD:** Over **97% shared** across NVIDIA Volta (`sm_70`), AMD RDNA2 (`gf

## 星数曲线

```mermaid
xychart-beta
    title "danexpo/chinook 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 21
    line [4, 10, 12, 14, 15, 16, 17, 19, 20, 20]
```

2026-12-07 4 → 2026-12-18 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4fa9de792943` · [字段定义](../../DATASET.md)*
