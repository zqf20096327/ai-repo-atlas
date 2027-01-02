# nicedreamzapp/claude-code-local

⭐ 3,747 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**用量超限后在本地模型上继续使用 Claude Code 的代理服务器**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Mac）或 llama.cpp（Linux/Windows）在本地运行开源模型，并以 Anthropic Messages API 格式响应 Claude Code，使 Claude Code 无需 API key 和云端即可继续工作。附带 keepgoing 命令恢复上一段 Claude Code 会话、单文件终端编码 Agent（Native Engine）、Doctor 环境自检脚本，以及语音、浏览器等多会话等附加组件。安装脚本按内存自动选模型，最低支持 16 GB 内存机器。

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

- 代理服务器直接以 Anthropic API 格式应答 Claude Code，无需中间翻译层
- 自动将各模型自身工具调用格式（Gemma 4、Qwen、Llama JSON）转为 Claude Code 工具调用并修复损坏 JSON
- keep going 命令在同一终端恢复上一段会话，可选免费云模型或本地模型
- 安装脚本按 Mac 内存自动匹配模型（8 GB 至 128 GB+ 分档）

## 适用场景

- Claude 用量达到 5 小时/周限额时继续当前编码会话
- 无网络或希望代码不出本机的环境下使用 Claude Code
- 在 16 GB MacBook 上以小模型逐步骤处理编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L57: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L64:  01. What I built. The glue that makes local models usable inside Claude Code
> L69: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3553 --> 3761
    line [3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3731, 3735, 3734, 3735, 3743, 3744, 3744]
```

2026-12-03 3,570 → 2027-01-02 3,744（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `abcf2cc4981c` · [字段定义](../../DATASET.md)*
