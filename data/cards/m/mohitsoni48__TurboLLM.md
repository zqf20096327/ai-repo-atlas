# mohitsoni48/TurboLLM

⭐ 298 · TypeScript · 推送 2026-11-29 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**本地 LLM 引擎运行器：按 GPU 自动调参并提供兼容 API**

基于 Node 的本地守护进程，一行 npx 命令启动并打开浏览器 UI。支持指向任意 llama-server 兼容二进制（官方版或社区 fork），加载时自动基准测试并生成默认启动参数，提供实测 tokens/sec 与 VRAM-fit 判定。暴露 OpenAI 与 Anthropic 兼容 API，可按需加载模型；内置 Hugging Face 浏览下载（断点续传、SHA-256 校验）。无 Electron、无 Python，离线运行；需 Node ≥22，仅做推理，不支持训练/微调。许可为 FSL-1.1，两年后各版本转为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 llama-server 兼容引擎/fork，自动探测能力并适配 UI
- 加载时自动基准测试并生成默认启动参数与 VRAM-fit 判定
- OpenAI 与 Anthropic 兼容 API，按需加载模型的网关
- GGUF 目录直接读取 + Hugging Face 应用内下载（断点续传）

## 适用场景

- 在本地 GPU 上用 Claude Code 等工具调用自建模型
- 免编译试用社区 llama.cpp fork（低比特 KV、投机解码）
- 复用已有的 LM Studio/Ollama GGUF 模型文件夹
- 为 agent 提供多模型按需切换的本地 API 网关

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: That one command starts a local daemon, opens a browser UI, and serves your models over an
> L52: - **🔌 Any engine, including forks.** Point it at any `llama-server`-compatible binary — a
> L61: - **🔌 Drop-in APIs.** OpenAI **and** Anthropic-compatible — so Claude Code and every existing

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-30"]
    y-axis "stars" 284 --> 299
    line [285, 290, 292, 294, 296, 297, 296, 298, 298]
```

2026-10-28 285 → 2026-11-30 298（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2064cf546742` · [字段定义](../../DATASET.md)*
