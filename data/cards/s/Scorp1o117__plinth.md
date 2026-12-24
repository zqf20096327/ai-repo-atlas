# Scorp1o117/plinth

⭐ 214 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**给 Windows/Linux 用户一键本地运行 LLM 并提供 OpenAI 兼容 API 的桌面工具**

Plinth 是桌面应用加命令行，运行本地语言模型：从 Hugging Face 读取 GGUF/safetensors 头部判断本机能否运行某模型、估计显存并推荐量化档，校验下载（SHA-256、可断点续传、内容寻址硬链接导入）后启动推理引擎。对外暴露固定的本地地址 http://127.0.0.1:17870/v1（OpenAI 兼容，另有 Anthropic Messages 格式转换），供 Cherry Studio、Chatbox、VS Code、Open WebUI、Claude Code 等客户端接入。支持实时监控速度与显存、内置引擎基准测试、多实例网关与嵌入端点。限制：同一时间运行一个模型（可通过实例网关并存多模型），Linux 对部分引擎为尽力支持。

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

- 下载前读取模型头部判断本机兼容性并推荐量化
- 固定本地端口提供 OpenAI 兼容与 Anthropic Messages API
- 实时监控 prefill/decode 速度、VRAM 并内置引擎基准测试
- 支持多实例网关并发与 /v1/embeddings 端点

## 适用场景

- 在本机一键下载并运行 Hugging Face 上的 GGUF 模型
- 给本地聊天客户端和编码工具提供一个固定的 API 地址
- 对比不同推理引擎在本机的运行速度
- 同时运行聊天与嵌入模型供多个客户端使用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Plinth is a desktop app and command line for Windows 10/11 x64 and Linux x86_64 (Ubuntu 24.04+, Debian 13+) that ru
> L31:  One address for every app The port does not change when the model does: OpenAI-compatible on <code>/v1</code>, plu
> L105: **Several models at once.** To keep two or more registered local instances running behind one gateway, write their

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `732e5f12f2b5` · [字段定义](../../DATASET.md)*
