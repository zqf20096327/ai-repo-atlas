# Indras-Mirror/Xolotl

⭐ 653 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**在单张游戏 GPU 上运行超大 MoE 模型的本地推理引擎与服务端**

面向 Linux/NVIDIA 环境的本地 MoE 模型推理引擎，自研多个模型引擎并原生支持 EXL3 与 GGUF 格式，提供 XQ/XQ-EXL3 量化、Kintsugi 修复、专家分层、运行时 LoRA 等机制。所有模型通过一个兼容 OpenAI 与 Anthropic 的服务端统一对外。一行脚本安装后按本机硬件自动调优；双卡场景由第二张卡承载专家而非切分层；放不进显存与内存的部分从 NVMe 读取。另提供 xol-release 机制，让本地模型临时让出 GPU 执行外部任务后自动恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行脚本安装并按本机硬件自调优（Linux/Windows）
- 统一 OpenAI 与 Anthropic 兼容服务端
- XQ/XQ-EXL3 量化、Kintsugi 修复、专家分层、运行时 LoRA
- xol-release：模型卸载让出 GPU 执行任务后自动回归

## 适用场景

- 在消费级 NVIDIA 显卡上本地运行超大 MoE 模型
- 本地部署 OpenAI 兼容接口给应用调用
- 让本地大模型把 GPU 让给渲染/训练等任务后自动恢复

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at about 60 tok/s (RTX 4090 + 3060, DSpark; 
> L21: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel
> L31: curl -fsSL https://raw.githubusercontent.com/Indras-Mirror/Xolotl/main/install.sh | sh

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 580 --> 656
    line [586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638, 639, 642, 641, 647, 650, 650]
```

2026-12-03 586 → 2027-01-02 650（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `07e41e5a1729` · [字段定义](../../DATASET.md)*
