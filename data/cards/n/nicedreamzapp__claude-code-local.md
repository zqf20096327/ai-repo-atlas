# nicedreamzapp/claude-code-local

⭐ 3,669 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**用完 Claude Code 限额后无缝切到本地模型继续编程的工具**

核心是一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Linux/Windows 走 llama.cpp）在本地运行开源模型，直接以 Anthropic Messages API 格式响应 Claude Code，并做工具调用 JSON 修复与 prompt 缓存复用。配套 keepgoing 命令在同终端恢复上次 Claude Code 会话（可选 OpenRouter 免费云模型），setup 按内存自动选模型，doctor 脚本检查环境，另有语音、浏览器、手机等可选拓展。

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

- 本地服务器直接说 Anthropic API 协议，Claude Code 无需 API key 即可接入
- 8 个本地模型 36 个真实业务任务的公开评测，Qwen4 35B-A3B 得分 94.3%
- keep going 命令延续原 Claude Code 会话到本地或免费云模型
- 按 Mac 内存自动选择 2B 到 27B 档位的模型，8 GB 起可用

## 适用场景

- Claude 用量达到 5 小时或每周限额时继续在本地写代码
- 离线/隐私敏感环境下保持 Claude Code 工作流
- 代码与对话数据不出本机

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L64: - 🏎️ **`agent/agent.py`**: the Native Engine, a one-file terminal coding agent with a short fixed system prompt so 

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3510 --> 3683
    line [3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669]
```

2026-11-20 3,524 → 2026-12-19 3,669（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `03f0180aaf7c` · [字段定义](../../DATASET.md)*
