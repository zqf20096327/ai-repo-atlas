# cutlerbenjamin1-cmd/qwen38-megakernel

⭐ 33 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/cutlerbenjamin1-cmd/qwen38-megakernel) · 个人维护

**单张 24GB GPU 跑 Qwen3.8-27B 的 CUDA 推理引擎与 API 服务器**

为单一模型（Qwen3.8-27B）构建的 CUDA 推理引擎与服务器：通过 MTP 头投机解码、精确会话缓存与低比特 KV 缓存预设，在 RTX 3090 上装下完整 262k 上下文并提供解码服务。对外暴露 OpenAI、Anthropic 与 Responses 三种 API，编码 agent 与聊天界面可直接接入。提供 Windows/Linux 预编译包，也可在 Linux/WSL2 或 Windows 从源码构建（需 CUDA 13.2 与相邻的 llama.cpp 仓库作 tokenizer）。声明贪婪输出与草稿数、缓存、平台无关，逐 bit 一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MTP 投机解码，每个 step 最多 7 个草稿（deep-pass 构建可达 15）
- 低比特 KV 预设（D/F）使 262k 完整上下文装入 24GB 显存
- 声明输出逐 bit 精确：与草稿数、缓存复用、操作系统无关
- 兼容 OpenAI、Anthropic 与 OpenAI Responses API，经 11 个编码 agent 测试

## 适用场景

- 在单张 3090 上本地跑长上下文模型供编码 agent 调用
- 多 agent 并发推理（--agents 4 多槽位）
- 需要可复现 agent 运行结果的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A CUDA engine and server built for one model. On an RTX 3090 it decodes 172 tok/s on short prompts and 120 tok/s wit
> L8: of its weight. It speaks the OpenAI, Anthropic and OpenAI Responses APIs, so coding agents and chat UIs connect to i
> L84: **From source on Linux or WSL2** (CUDA 13.2, llama.cpp next to this repository for its tokenizer and image library)

## 星数曲线

```mermaid
xychart-beta
    title "cutlerbenjamin1-cmd/qwen38-megakernel 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 34, 33, 32, 33, 32, 33, 33]
```

2026-12-01 29 → 2026-12-31 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `13b6ec4618b6` · [字段定义](../../DATASET.md)*
