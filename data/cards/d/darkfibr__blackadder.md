# darkfibr/blackadder

⭐ 39 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/darkfibr/blackadder) · 个人维护

**面向 AMD RDNA2/RADV 的 Vulkan LLM 推理引擎与 drop-in 服务器**

以 C++17 与 Vulkan 1.2 编写、面向 AMD RDNA2 / Mesa RADV 的 LLM 推理引擎，是 1picassoai/orochi 的 AGPL-3.0 分支。读取 GGUF 模型，提供单二进制服务器，兼容 OpenAI、Ollama 与 llama-server API 端点，并内嵌 Web 聊天界面与零泄漏热切换模型功能。README 给出在 RX 6800 XT（16 GB VRAM）上的基准数据表。仅提供 Linux/Mesa RADV 构建路径，通过 git clone 源码编译，构建依赖 g++、glslangValidator 与 Vulkan headers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 drop-in 服务器，兼容 OpenAI、Ollama 与 llama-server API 端点
- 内嵌 Web 聊天界面，支持跨架构热切换模型且零 VRAM 泄漏
- 纯 C++17 + Vulkan 1.2，不依赖 CUDA 与 Python 运行时
- 支持 64K QSA 稀疏注意与 1M KV-Vault 长上下文（README 数据）

## 适用场景

- 在 AMD RDNA2 显卡上本地运行量化 GGUF 大模型
- 为 Open WebUI、Cline、Aider、Cursor 等客户端提供本地推理后端
- 替代 Ollama/llama-server API 的单机部署场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Bare-Metal C++17 + Vulkan 1.2 LLM Inference Engine &amp; Drop-In Server for AMD RDNA2 / Mesa RADV
> L27: - **100% Drop-In Server Compatibility (OpenAI + Ollama + `llama-server` + Phoenix Bouncer):** Single-binary drop-in

## 星数曲线

```mermaid
xychart-beta
    title "darkfibr/blackadder 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 23 --> 40
    line [24, 39]
```

2026-12-21 24 → 2026-12-22 39（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a5a7cfbadb9e` · [字段定义](../../DATASET.md)*
