# nicedreamzapp/claude-code-local

⭐ 3,630 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上继续运行的本地推理代理服务器**

一个 Python 服务器（proxy/server.py），用 Apple MLX（Linux/Windows 用 llama.cpp）在本机运行开源模型，并以 Anthropic Messages API 格式（含流式与工具调用 JSON 修复、跨轮 prompt 缓存复用）响应 Claude Code，使 Claude Code 在用量耗尽后无需 API key 即可在本地模型上继续同一会话。附带 keepgoing 会话恢复、单文件终端编码 Agent、内存分档自动选模型脚本、doctor 诊断与桌面启动器，以及语音、浏览器、手机等可选插件。要求 Apple Silicon Mac（M1+）或 Linux/Windows，16 GB 内存可运行小档模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务器直接讲 Anthropic Messages API，无需中间翻译层
- 把 Gemma 4/Qwen/Llama JSON 工具调用格式转换为 Claude Code 工具调用并修复损坏 JSON
- 按 Mac 内存自动选模型（8 GB 到 96 GB+ 分档）
- keep going 命令在同一终端恢复上次 Claude Code 会话，可选 OpenRouter 免费云模型

## 适用场景

- Claude Code 用量达到 5 小时/周限额后继续当前任务
- 希望代码与对话不出本机的离线编码会话
- 在低配 16 GB MacBook 上运行小档本地模型配合 Claude Code

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L44: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L56: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L58: - 🏎️ **`agent/agent.py`**: the Native Engine, a one-file terminal coding agent with a short fixed system prompt so 

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3353 --> 3655
    line [3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630]
```

2026-11-07 3,378 → 2026-12-07 3,630（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8d5b5f2a735c` · [字段定义](../../DATASET.md)*
