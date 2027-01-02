# Fancazista/colab-run-llm

⭐ 4 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Fancazista/colab-run-llm) · [官网](https://samuele.lol/writing/colab-run-llm/) · 个人维护

**在免费 Colab GPU 上以一行命令跑 GGUF 大模型并对外提供 API**

以 Google Colab 笔记本形式提供的运行方案：在免费 T4（可选 L4/A100/H100）上通过 llama.cpp 或 Strata 加载 26B-35B GGUF 模型，经 keepalive SSE 代理与 Cloudflare 隧道对外提供 OpenAI 与 Anthropic 兼容 API。提供 21 个按 GPU 层级校准的模型配置、内置基准脚本（tok/s、TTFT、VRAM），一条命令自动配置 Claude Code、pi、Hermes 等客户端。VM 在基准结束后自动终止；仅 Colab 运行，无本地安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 与 Strata 双引擎，原生提供 /v1/chat/completions 与 /v1/messages
- KeepaliveProxyServer 每 15 秒发送 keepalive，避免长 prefill 期间隧道断连
- 21 个按 VRAM 校验的模型配置，覆盖 6 档 GPU（t4_16gb 至 h100_80gb）
- 一条 curl/PowerShell 命令自动配置多个编码客户端并做原子备份

## 适用场景

- 无本地 GPU 时在免费 Colab 上托管大模型供本地工具调用
- 为 Claude Code 等编码客户端接入自建 API 端点
- 复现脚本记录不同 GGUF 模型在 T4 上的速度与显存数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Run 26B to 35B GGUF models on a free Google Colab T4 and plug it into Claude Code, `pi`, Hermes, or DeepSeek Harne
> L57: The command fetches model, context window, vision, and reasoning from `GET <url>/v1/colab-config`. It defaults to `
> L64: - **21 VRAM-calibrated profiles.** Detects the GPU via `nvidia-smi` and validates every YAML profile against `profi

## 星数曲线

```mermaid
xychart-beta
    title "Fancazista/colab-run-llm 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd91d0c42135` · [字段定义](../../DATASET.md)*
