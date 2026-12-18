# nicedreamzapp/claude-code-local

⭐ 3,666 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换到本地模型继续工作的代理服务器**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式响应 Claude Code，将请求转发到本机运行的开放模型（Mac 用 Apple MLX，Linux/Windows 用 llama.cpp），支持流式输出、将各模型自有工具调用格式转换为 Claude Code 工具调用并修复损坏的工具 JSON、跨轮次复用提示缓存。附 keepgoing 命令在本机续接上一次 Claude Code 会话、单文件终端编码 Agent、按内存自动选型的安装脚本与诊断工具。面向遇到 Claude 用量限制或无 API key 的开发者。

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

- 直接说 Anthropic Messages API 的本地服务器，无需 API key、无中间翻译层
- 将 Gemma/Qwen/Llama 等模型自有工具调用格式转换为 Claude Code 工具调用并修复损坏 JSON
- keep going 命令在同一终端续接上次 Claude Code 会话，可选 OpenRouter 免费云模型
- 按 Mac 内存（8/16/32/64/96 GB 档）自动选择安装对应模型

## 适用场景

- Claude Code 用量或额度用尽时，切换到本地模型继续同一任务
- 离线环境下在 Apple Silicon Mac 上运行 Claude Code 编码流程
- 小内存 MacBook（16 GB）上限制为单步请求继续编码工作

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3508 --> 3680
    line [3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666]
```

2026-11-19 3,522 → 2026-12-18 3,666（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b17a935f6f93` · [字段定义](../../DATASET.md)*
