# guoqingbao/xinfer

⭐ 366 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 实现的 LLM 推理运行时，免 Python/PyTorch 依赖**

以纯 Rust 编写的 LLM 推理运行时，支持 CUDA（Linux/Windows）与 Metal（macOS）后端，提供 OpenAI/Anthropic 兼容 API、Chat UI、Agent 工作区、MCP 工具调用与结构化输出。内置 Flash Attention、连续批处理、前缀缓存、KV 缓存压缩（TurboQuant 2–4 bit）、投机解码（MTP/DFlash2）、MoE 专家卸载、多节点张量并行与 Prefill-Decode 分离。支持 Safetensors/GGUF/ISQ 量化格式，附代码示例覆盖从 HuggingFace 模型 ID 或本地路径加载运行。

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

- 纯 Rust 后端，无 Python/PyTorch 依赖，提供可选 PyO3 绑定
- TurboQuant KV 缓存压缩（2–4 bit），支持 30B+ 模型跑在 24/32 GB 消费级 GPU
- 支持多节点张量并行、PD 分离、MoE 专家卸载与投机解码
- 提供 OpenAI/Anthropic 兼容 API 与内置 Chat/Agent UI

## 适用场景

- 在消费级 GPU 上本地运行 30B+ 大模型并延长上下文
- 为应用提供 OpenAI/Anthropic 兼容的推理 API 服务
- 跨多台机器分发大规模模型推理
- 在 V100 等旧款 GPU 上以软件 FP4 方式运行新模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, coding agent, chat and server monitoring, MCP tool callin

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 355 --> 367
    line [356, 357, 359, 360, 362, 363, 364, 365, 364, 365, 366, 366]
```

2026-11-28 356 → 2026-12-27 366（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `f134be9d1bd9` · [字段定义](../../DATASET.md)*
