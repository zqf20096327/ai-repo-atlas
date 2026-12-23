# YuhuaBillChen/justfit-llm

⭐ 23 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/YuhuaBillChen/justfit-llm) · [官网](https://yuhuachen.com/justfit) · 个人维护

**在 24GB Apple silicon Mac 上本地运行长上下文 LLM 的推理服务器**

面向 Apple silicon Mac 的本地 LLM 推理服务器：默认运行 Inkling 2 Mini（语言与视觉模型），`--model` 可切换到 Qwen3.8-27B 或 Bonsai 2 27B，24GB 机型支持约 49 万 token 上下文。`justfit serve` 单端口同时提供 OpenAI（Chat Completions、Responses）、Anthropic（Messages）与 Ollama 兼容 API；推理路径为原生 Rust/C++/Metal/Switt 实现，无 Python。首次启动从 Hugging Face 下载约 20.6GB 权重，支持 draft-tree 解码、ANE 视觉程序与多轮前缀复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24GB 统一内存 Mac 上运行约 491K token 上下文（Inkling 2 Mini）
- 单端口提供 OpenAI/Anthropic/Ollama 三种兼容 API
- 原生实现（Rust/C++-Metal/Swift），推理时不运行 Python
- draft-tree 解码、ANE 编译视觉程序、多轮状态复用

## 适用场景

- 在 24GB Mac 上本地跑长上下文对话与文档处理
- 用 Claude Code、Codex CLI、Ollama 客户端接入本地模型
- 为本地开发工具提供 OpenAI 兼容端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: JustFit serves Inkling 2 Mini, a language-and-vision model, on Apple silicon
> L22: ~/.justfit/bin/justfit serve
> L76: `justfit serve` speaks the OpenAI (Chat Completions, Responses), Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "YuhuaBillChen/justfit-llm 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 11 --> 24
    line [12, 14, 16, 17, 19, 21, 22, 23, 23]
```

2026-11-24 12 → 2026-12-23 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7ee49f066582` · [字段定义](../../DATASET.md)*
