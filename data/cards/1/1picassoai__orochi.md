# 1picassoai/orochi

⭐ 46 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/1picassoai/orochi) · [官网](https://orochi.juvina.ai) · 组织维护 · 中文 README

**纯 C++17/Vulkan+Metal 本地推理引擎，跑前沿大模型**

以单一二进制形式分发的本地 LLM 推理引擎，基于 C++17 与 Vulkan 1.2 / Metal 4 后端，不依赖 CUDA。支持读取 GGUF 格式模型（Kimi-K2、DeepSeek、GLM、Qwen 等）并分层 MoE 路由与投机解码；内置 Web Chat UI，对外提供 OpenAI、Anthropic /v1/messages 与 Ollama 兼容 API，可直连 Claude Code。提供 Linux/Windows/macOS 构建与 Hugging Face Endpoints 容器部署，支持 --slots 1..32 连续批处理与 .orokv KV 缓存存取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制内置 Web Chat UI 与 OpenAI/Ollama/Anthropic 三套 API
- 原生 Anthropic /v1/messages 端点，Claude Code 可直连本地模型
- Vulkan 1.2（Linux/Windows NVIDIA/AMD）与 Metal 4（Apple Silicon）双后端
- JIT 4-bit S4 量化与 .orokv KV 缓存冷恢复

## 适用场景

- 在没有 CUDA 的 AMD GPU 或 Apple Silicon 上本地运行大模型
- 把 Claude Code 指向本地或私有端点模型使用
- 通过 HF Inference Endpoints 私有部署推理服务
- 消费级 16 GB 显卡上运行 1M 上下文推理

## 场景标签

`推理引擎` `聊天机器人` `编码 Agent` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L7:  Pure C++17 · Vulkan 1.2 + Metal 4 · Single Binary Frontier Inference Engine
> L107: Built-in **Web Chat UI**, **OpenAI (`/v1/chat/completions`)**, **Ollama (`/api/*`)**, and **Anthropic (`/v1/messag

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1 --> 50
    line [5, 13, 15, 20, 23, 24, 25, 26, 29, 44, 46, 46]
```

2026-12-18 5 → 2027-01-02 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c90c2edbb743` · [字段定义](../../DATASET.md)*
