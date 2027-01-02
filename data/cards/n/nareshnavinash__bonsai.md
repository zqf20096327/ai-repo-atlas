# nareshnavinash/bonsai

⭐ 10 · Go · MIT · 推送 2026-04-04 · [GitHub](https://github.com/nareshnavinash/bonsai) · [官网](https://nareshnavinash.github.io/bonsai/) · 个人维护

**本地运行 1-bit Bonsai 模型的 CLI：自动管理 llama.cpp 服务**

Go 编写的 CLI 工具，用于在本地运行 prism-ml 的 1-bit 量化模型（GGUF 格式）。自动从 HuggingFace 下载模型、管理 llama.cpp server 生命周期（启动/PID/健康检查），并暴露 OpenAI 兼容 API 供任意 OpenAI SDK/LangChain 等客户端接入。模型按短名 pull 管理（pull/list/rm/cp），单二进制约 1,500 行代码。需预装 llama.cpp server（brew 或源码编译）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置运行：bonsai run 自动启动服务器并加载模型
- 从 HuggingFace 按短名下载 GGUF 模型（bonsai-8b/4b/1.7b）
- 暴露 /v1/chat/completions 等 OpenAI 兼容端点
- 兼容任意 OpenAI 兼容后端，可指向 Ollama/vLLM

## 适用场景

- 在消费级硬件上本地运行 1-bit 量化模型聊天
- 为 Cursor/Continue.dev 等客户端提供本地 OpenAI 兼容 API
- 用 CLI 管理本地 GGUF 模型的下载与删除

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: bonsai — Run 1-bit LLMs locally
> L10: Bonsai is a CLI that makes it easy to run prism-ml's Bonsai 1-bit quantized models locally using llama.cpp. These m
> L41: - **Server lifecycle management** -- auto-start, PID tracking, health checks

## 星数曲线

```mermaid
xychart-beta
    title "nareshnavinash/bonsai 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e8534882e9b6` · [字段定义](../../DATASET.md)*
