# Scorp1o117/plinth

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**Windows/Linux 本地 LLM 桌面运行器：选模型即提供 OpenAI 兼容 API**

面向 Windows 10/11 x64 与 Linux x86_64 的桌面应用与命令行：读取 GGUF/safetensors 头部判断 Hugging Face 模型能否在本机运行、估算显存与推荐量化，校验式断点下载模型，启动 llama.cpp、Strata、PolyStrata、Basalt 推理引擎之一，并在固定本地地址提供 OpenAI 兼容 API 与 Anthropic Messages 接口。支持实时监控（速度/显存/GPU）、内置引擎基准、实例网关模式与嵌入接口，界面提供英文与简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前读取模型头部判断硬件适配与显存需求
- 固定本地地址提供 OpenAI 兼容 /v1 API 与 Anthropic Messages
- SHA-256 校验、损坏隔离与内容寻址硬链接导入
- 实例网关模式支持多模型并发流与 /v1/embeddings

## 适用场景

- 在本地电脑下载并运行 Hugging Face 上的 GGUF 模型
- 给 Cherry Studio、Chatbox、Open WebUI、Claude Code 等客户端提供统一本地 API
- 在本机对比不同推理引擎的速度表现
- 用 CLI 以实例方式同时运行聊天与嵌入模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L76: **OpenAI-compatible** (Cherry Studio, Chatbox, VS Code, Open WebUI, the OpenAI SDKs):
> L107: **Several models at once.** To keep two or more registered local instances running behind one gateway, write their

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 231
    line [37, 64, 81, 100, 124, 136, 153, 163, 168, 176, 186, 194, 205, 214]
```

2026-12-10 37 → 2026-12-24 214（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `90a9121a62b0` · [字段定义](../../DATASET.md)*
