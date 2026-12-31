# nicedreamzapp/claude-code-local

⭐ 3,743 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量超限后切换到本地模型继续工作**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式应答 Claude Code，使其在无 API key、无云端的条件下使用 MLX（Apple Silicon）或 llama.cpp（Linux/Windows）运行的本地模型。配套 keep going 命令在同一终端续接上一次 Claude Code 会话，setup 按机器内存自动选型；含终端编码 agent、工具调用 JSON 解析与提示缓存复用、doctor 自检脚本及 voice/browser 等附加组件。需 Apple Silicon Mac 或 Linux/Windows 机器与 Claude Code。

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

- 代理服务器直接说 Anthropic Messages API 格式，Claude Code 无需改动
- 8GB 起 MacBook 可运行，setup 按内存自动选择模型
- keep going 在同一终端续接上次 Claude Code 会话（本地或 OpenRouter 免费云模型）
- 工具调用格式转换（Gemma 4/Qwen/Llama JSON→Claude 工具调用）与 prompt 缓存复用

## 适用场景

- Claude Code 用量达限时在本地模型上继续当前任务
- 无网络/无 API key 环境下保持编码工作流离线可用
- 按 Mac 内存档位自动装一个能跑的本地编码模型

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L57: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L64:  01. What I built. The glue that makes local models usable inside Claude Code
> L72: - 🔋 **`bin/keepgoing`** + `bin/keepgoing.py`: finds your last Claude Code conversation in this folder and resumes i

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3543 --> 3761
    line [3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3731, 3735, 3734, 3735, 3743]
```

2026-12-01 3,561 → 2026-12-31 3,743（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `758192fb7e85` · [字段定义](../../DATASET.md)*
