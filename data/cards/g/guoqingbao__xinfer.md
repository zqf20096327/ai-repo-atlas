# guoqingbao/xinfer

⭐ 367 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 的 LLM 推理引擎：无需 PyTorch/Python 运行模型**

以 Rust 实现的 LLM 推理运行时，提供 OpenAI/Anthropic 兼容 API、聊天界面、编码 agent 工作区、MCP 工具调用、结构化输出与嵌入端点。支持 Llama、Qwen、DeepSeek、GLM、Mistral、Gemma、Phi 等模型系列，读取 Safetensors/GGUF/ISQ 格式，提供 KV 缓存压缩、推测解码、MoE 专家卸载、LoRA 按请求切换与多机张量并行。面向需要本地/自托管 LLM 推理服务的开发者。Linux/macOS 提供安装脚本、npm 与 Python 包，Windows 提供安装脚本；CUDA（Linux/Windows）与 Metal（macOS）后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 后端，无 PyTorch 与 Python 运行时依赖，核心调度/注意力逻辑小于 5000 行
- KV 缓存压缩（2–4 bit TurboQuant）与推测解码（draft model + 多 token 预测）
- OpenAI/Anthropic 兼容 API，附带聊天界面与编码 agent 工作区
- 支持多 GPU 张量并行与基于 TCP NCCL 的多节点并行，MoE 专家权重可卸载到主机内存

## 适用场景

- 在自有 GPU 服务器上部署 OpenAI 兼容的本地推理 API
- 用内置聊天界面与 agent 工作区进行编码辅助
- 在显存有限的消费级 GPU 上以低比特 KV 缓存运行大上下文 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, coding agent, chat and server monitoring, MCP tool callin

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 358 --> 368
    line [359, 360, 362, 363, 364, 365, 364, 365, 366, 367, 367]
```

2026-12-03 359 → 2027-01-01 367（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2f7e4a39c78d` · [字段定义](../../DATASET.md)*
