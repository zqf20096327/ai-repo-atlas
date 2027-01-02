# cutlerbenjamin1-cmd/qwen38-megakernel

⭐ 34 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/cutlerbenjamin1-cmd/qwen38-megakernel) · 个人维护

**在单张 24GB GPU 上运行 Qwen3.8-27B 的 CUDA 推理引擎与服务器**

为 Qwen3.8-27B 单一模型构建的 CUDA 推理引擎与服务器，提供 OpenAI、Anthropic 与 OpenAI Responses 兼容 API，供编码代理与聊天界面直接连接。核心机制包括：基于模型自身 MTP 头的投机解码（每步最多 7 个 draft）、位级一致的会话缓存、低比特 KV cache 预设（5-6 bit 存储旧上下文、最近位置保持 8 bit）以在 24 GB 显存容纳完整 262k 上下文。提供 Windows 与 Linux 预编译包，也可从源码构建；源码构建需要 CUDA 13.2 并依赖相邻的 llama.cpp 仓库提供 tokenizer 与图像库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MTP 投机解码在任意 draft 数下保持贪心输出逐位一致
- 低比特 KV 预设使 262k 上下文装入 24 GB 显存
- 提供 OpenAI、Anthropic 与 Responses 兼容 API
- 支持 `--agents` 多代理并行服务

## 适用场景

- 在单张 RTX 3090 上本地运行 27B 模型并提供 API 服务
- 为编码代理提供长上下文本地推理后端
- 需要可复现（位级一致）输出的代理工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A CUDA engine and server built for one model. On an RTX 3090 it decodes 176 tok/s on short prompts and, with 100k to
> L8: OpenAI, Anthropic and OpenAI Responses APIs, so coding agents and chat UIs connect to it directly.
> L65: - **OpenAI, Anthropic and Responses APIs**, tested with 11 coding agents and chat UIs.

## 星数曲线

```mermaid
xychart-beta
    title "cutlerbenjamin1-cmd/qwen38-megakernel 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 35
    line [31, 34, 33, 32, 33, 32, 33, 34, 34]
```

2026-12-03 31 → 2027-01-02 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `38e34d206080` · [字段定义](../../DATASET.md)*
