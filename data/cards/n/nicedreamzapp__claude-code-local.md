# nicedreamzapp/claude-code-local

⭐ 3,664 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**Claude Code 用量用尽后切换本地模型继续的代理服务器**

由一个 Python 代理服务器（proxy/server.py）组成：在 Mac 上经 Apple MLX（Linux/Windows 用 llama.cpp）运行开源本地模型，并以 Anthropic Messages API 格式（含流式与工具调用 JSON 修复）响应 Claude Code，从而在用量限额后无需 API key 继续同一会话。附带 keepgoing 命令恢复最近会话、单文件终端编码 Agent、按 Mac 内存自动选型的安装脚本、doctor 自检脚本及语音/浏览器/手机等可选 add-on。MIT 许可，依赖本机已装或由安装器补装的 Claude Code 与 Python 3.12。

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

- 代理服务器直接说 Anthropic API 格式，中间无翻译层，复用 prompt cache
- keep going 命令在原终端恢复 Claude Code 会话到本地或 OpenRouter 免费云模型
- 8 个本地模型、36 个真实业务任务的公开评测，Qwen4 35B-A3B 以 94.3% 胜出
- 按 Mac 内存（8GB 起）自动选择模型，支持语音/浏览器/iPhone 等 add-on 一键安装

## 适用场景

- 5 小时/周用量限额触发后在本地模型上继续当前编码任务
- 无 API key、离线环境下用 Claude Code 工作流处理私有代码
- Mac 内存不同档位自动匹配可运行的本地模型

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3506 --> 3678
    line [3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664]
```

2026-11-18 3,520 → 2026-12-17 3,664（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `9be8716d597e` · [字段定义](../../DATASET.md)*
