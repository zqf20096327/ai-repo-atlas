# guoqingbao/xinfer

⭐ 365 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 实现的 LLM 推理引擎：无 Python 依赖地本地运行模型**

以 Rust 编写的 LLM 推理引擎，去除 PyTorch 与 Python 运行时依赖，通过 CLI、OpenAI/Anthropic 兼容 API 与内置聊天 Web UI 提供服务。核心机制包括 Flash Attention/FlashInfer/CUDA Graphs、continuous batching、prefix caching、PD 分离、TurboQuant 2–4 bit KV 缓存压缩与 NVFP4/ISQ 量化；支持 GGUF、Safetensors 等格式与多模态模型。面向需要在 GPU 环境部署推理服务的开发者。构建需 Rust 工具链，CUDA Toolkit 为可选项（macOS 走 Metal）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 后端，零 Python 依赖，提供 PyO3 可选 Python 绑定
- TurboQuant KV 缓存压缩（2–4 bit）扩展上下文至多 3.9×
- 支持 MCP 工具调用、结构化输出（llguidance）、多模态与嵌入端点
- 多节点张量并行与 Prefill-Decode 分离部署

## 适用场景

- 在消费级 GPU 上本地部署 30B+ 模型的推理服务
- 为 Agent 工具（Claude Code 等）提供 OpenAI 兼容后端
- 长上下文场景下用 KV 压缩扩展可用上下文长度
- 跨 Linux/Windows(CUDA) 与 macOS(Metal) 统一部署推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, built-in ChatGPT-style Web UI, MCP tool calling, structur

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 355 --> 366
    line [356, 357, 359, 360, 362, 363, 364, 365, 364, 365]
```

2026-11-25 356 → 2026-12-24 365（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7aaaebc4f0b7` · [字段定义](../../DATASET.md)*
