# cutlerbenjamin1-cmd/qwen38-megakernel

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/cutlerbenjamin1-cmd/qwen38-megakernel) · 个人维护

**在单张24GB GPU上运行Qwen3.8-27B的CUDA推理服务器**

为单一模型（Qwen3.8-27B）构建的 CUDA 推理引擎与服务器，运行于 RTX 30 系（sm_86）GPU。核心机制：使用模型自身 MTP 头做投机解码（最多7 drafts），提供确定性输出保证——greedy 输出不随 draft 数、缓存复用或跨平台（Windows/Linux）变化；通过低比特 KV 预设（旧位置 5-6 bit，最新约2.5k位置 8 bit）在 24GB 显存内容纳完整 262k 上下文。暴露 OpenAI、Anthropic 与 OpenAI Responses 三种 API，供编码 agent 与聊天界面直连。提供 Windows/Linux 预编译包，也支持从源码构建。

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

- MTP 投机解码，单卡解码速度相对 llama.cpp 提升至 1.7-2.2 倍（README 自测数据）
- 确定性输出：greedy 结果不随 draft 数、缓存或操作系统变化
- 低比特 KV 缓存预设使 262k 全上下文容纳于 24GB 显存
- 提供 OpenAI、Anthropic 与 Responses 兼容 API，支持 --agents 多会话并发

## 适用场景

- 在一张 24GB 显卡上本地运行长上下文 LLM 服务
- 为本地编码 agent 提供 OpenAI/Anthropic 兼容 API 端点
- 需要可复现 token 输出的 agent 实验与调试
- 多 agent 并发本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # qwen38-megakernel
> L5: A CUDA engine and server built for one model. On an RTX 3090 it decodes 172 tok/s on short prompts and 120 tok/s wit
> L8: of its weight. It speaks the OpenAI, Anthropic and OpenAI Responses APIs, so coding agents and chat UIs connect to i

## 星数曲线

```mermaid
xychart-beta
    title "cutlerbenjamin1-cmd/qwen38-megakernel 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-24"]
    y-axis "stars" 22 --> 35
    line [23, 28, 29, 30, 31, 34, 33, 32, 33]
```

2026-11-25 23 → 2026-12-24 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d0edbbef63bc` · [字段定义](../../DATASET.md)*
