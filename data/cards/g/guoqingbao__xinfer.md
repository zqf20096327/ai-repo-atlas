# guoqingbao/xinfer

⭐ 367 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 的本地 LLM 推理运行时：加载开源模型并输出推理结果**

xInfer 是纯 Rust 编写的 LLM 推理引擎与服务器，无 Python/PyTorch 依赖，支持 CUDA（Linux/Windows）与 Metal（macOS）后端。提供 OpenAI/Anthropic 兼容 API、Chat UI、Agent UI 编码工作区、MCP 工具调用、结构化输出与嵌入端点。支持 Safetensors/GGUF/ISQ 格式的多种开源模型（Qwen、LLaMa、DeepSeek、GLM、Gemma 等），提供 KV cache 2-4 bit 压缩、MoE 专家卸载、投机解码与多 GPU 张量并行。安装途径包括安装脚本、npm 包与 macOS 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 后端，零 Python 依赖，核心调度与注意力逻辑少于 5000 行
- 支持 CUDA/Metal 双后端，同一二进制与 API，多 GPU 张量并行
- TurboQuant KV cache 压缩（2-4 bit）与 MoE 专家卸载到主机内存
- 内置 Chat UI、Agent UI 与 MCP 工具调用，提供 OpenAI/Anthropic 兼容 API

## 适用场景

- 在本地 GPU 或 Apple Silicon 上运行开源大模型推理服务
- 为编码 agent 搭配本地推理 API 与代码工作区
- 在有限显存的单卡上运行大参数 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, coding agent, chat and server monitoring, MCP tool callin
> L152: ## 🧠 Supported Models

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 359 --> 368
    line [360, 362, 363, 364, 365, 364, 365, 366, 367, 367]
```

2026-12-04 360 → 2027-01-02 367（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9c0d99eb6ddf` · [字段定义](../../DATASET.md)*
