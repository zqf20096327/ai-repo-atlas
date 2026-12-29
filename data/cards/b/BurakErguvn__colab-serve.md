# BurakErguvn/colab-serve

⭐ 3 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/BurakErguvn/colab-serve) · 个人维护

**在 Google Colab GPU 上按需启停的 OpenAI 兼容 LLM 服务器**

本地代理（127.0.0.1:8000）接收 OpenAI 格式请求，通过官方 Colab API 与 colab ssh 隧道在 Colab 上按请求创建 GPU VM，运行预编译 llama.cpp llama-server 加载 Hugging Face GGUF 模型；空闲 10 分钟自动删除 VM（scale-to-zero），支持 T4/L4/A100/G4 分层调度、降级回退、请求合并与 reasoning_effort 控制。需 Linux/macOS、SSH key、google-colab-cli、Python 3.15+ 及含 GPU 算力额度的 Colab 套餐；单请求上下文上限 64K。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首个请求开 VM、空闲 10 分钟自动删除的 scale-to-zero 调度
- 通过 OpenSSH ProxyCommand 隧道转发，无需 VPS/FRP/Caddy
- T4/L4/A100/G4 分层自动选择与请求排队、keepalive
- reasoning_effort/off/low/high/xhigh 与 16384 token 思考预算控制

## 适用场景

- 让 OpenCode/Claude Code 等编码工具用 Colab GPU 跑开源 GGUF 模型
- 按用量付费、空闲不计费的低成本 LLM 推理
- 多 agent 场景下排队共享一张 Colab GPU

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: **Scale-to-zero OpenAI-compatible LLM server on Google Colab GPUs** — with automatic `T4 / L4 / A100 / G4` scaling, 
> L17:     H["OpenCode / Pi / Agents"] -->|"OpenAI API\n(model + reasoning_effort)"| P["colab-serve\nLocal Proxy (127.0.0.
> L30: - **Scale-to-Zero with Idle Reaper:** Provisions a Colab GPU VM on the first request and automatically deletes it a

## 星数曲线

```mermaid
xychart-beta
    title "BurakErguvn/colab-serve 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ca6d8885cecb` · [字段定义](../../DATASET.md)*
