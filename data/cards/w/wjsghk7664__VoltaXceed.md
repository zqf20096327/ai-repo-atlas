# wjsghk7664/VoltaXceed

⭐ 18 · Cuda · MIT · 推送 2026-12-24 · [GitHub](https://github.com/wjsghk7664/VoltaXceed) · 个人维护 · 中文 README

**面向 NVIDIA Volta (V100/Titan V) GPU 的三层卸载 LLM 推理引擎**

用 C++20/CUDA 编写的独立推理引擎，专门针对 Volta sm_70 架构（Tesla V100 16/32GB、Titan V）。运行 Qwen4、Qwen3.8-Flash-Next、Mistral 5 等模型，核心机制包括 VTQ 张量核心内核、VRAM/RAM/SSD 三层自动卸载、投机解码、--lang-guard 语言控制，以及兼容 OpenAI/Anthropic/Ollama 的 HTTP 服务。仅支持 Linux x86_64、CUDA 12.8/12.9 与 R590 以下专有驱动，作者明确声明不做通用框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 VRAM↔RAM↔SSD 自动卸载与 CPU MoE 混合推理
- 投机解码支持 DFlash2-B16、DMTP 与原生 MTP
- 内置 vx pull 从 Hugging Face 拉取预量化模型（SHA-256 校验）
- 提供 OpenAI/Anthropic/Ollama 兼容 HTTP 服务器

## 适用场景

- 让手里的 V100/Titan V 跑大参数量 MoE 模型
- VRAM 不够时把权重卸载到内存和 SSD 继续推理
- 用兼容 OpenAI 的本地 API 服务替换云端调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **VoltaXceed** is a standalone C++20/CUDA inference engine engineered specifically for **NVIDIA Volta (`sm_70`: Tesl
> L83: VoltaXceed is intentionally specialized for Volta (`sm_70`) rather than a general-purpose framework:
> L86: - **Platform**: Linux `x86_64` (`AVX2`), **CUDA 12.8 / 12.9** *(CUDA 13.x dropped `sm_70`)*, and NVIDIA proprietary

## 星数曲线

```mermaid
xychart-beta
    title "wjsghk7664/VoltaXceed 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 19
    line [10, 14, 18]
```

2026-12-21 10 → 2026-12-25 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6af32709621f` · [字段定义](../../DATASET.md)*
