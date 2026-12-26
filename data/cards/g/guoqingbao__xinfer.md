# guoqingbao/xinfer

⭐ 366 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 的 LLM 推理运行时：无需 Python/PyTorch 本地跑模型**

以 Rust 实现的 LLM 推理引擎，通过纯后端运行模型推理，不依赖 PyTorch 与 Python 运行时。提供 OpenAI/Anthropic 兼容 API、内置聊天 Web UI、MCP 工具调用、结构化输出与嵌入/分词端点；支持 TurboQuant KV 缓存压缩（2–4 bit）、推测解码（MTP/DFlash2）、MoE expert offloading、多节点张量并行与 Prefill-Decode 分离。支持 CUDA 与 Metal 后端，可经安装脚本、npm 包或源码构建部署。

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

- OpenAI/Anthropic 兼容 API 与内置聊天 Web UI
- TurboQuant 2–4 bit KV 缓存压缩扩展上下文长度
- 支持推测解码、多节点张量并行与 PD 分离部署
- 覆盖 GGUF/Safetensors 多种量化格式与多模态模型

## 适用场景

- 在消费级 GPU 上运行 30B+ MoE 模型并长上下文推理
- 为应用提供本地 OpenAI 兼容推理 API
- 多机多卡分布式部署大模型推理服务
- macOS Apple Silicon 上本地运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, built-in ChatGPT-style Web UI, MCP tool calling, structur
> L143: * ✅ LLaMa (LLaMa2, LLaMa3, **LLaMa4**, IQuest-Coder)

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 355 --> 367
    line [356, 357, 359, 360, 362, 363, 364, 365, 364, 365, 366, 366]
```

2026-11-27 356 → 2026-12-26 366（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `efb2a6e2c8f1` · [字段定义](../../DATASET.md)*
