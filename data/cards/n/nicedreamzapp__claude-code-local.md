# nicedreamzapp/claude-code-local

⭐ 3,728 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换到本地模型的代理服务器**

一个 Python 代理服务器（proxy/server.py）以 Anthropic Messages API 格式响应 Claude Code 请求，将请求转给本地运行的模型：Mac 上经 Apple MLX，Linux/Windows 上经 llama.cpp，无需 API key。附带工具调用格式转换与损坏 JSON 修复、提示缓存复用、单文件终端编码 Agent（Native Engine），以及 keep going 命令——在 Claude Code 用量达限后于同一终端恢复对话到本地或 OpenRouter 免费云模型。安装脚本按 Mac 内存自动选择模型档位，最低支持 16 GB。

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

- 代理服务器直接说 Anthropic API 格式，无需中间翻译层
- keep going 命令在同一终端续接 Claude Code 对话
- 按 Mac 内存自动挑选模型档位（8 GB 到 96 GB+ 分档）
- 工具调用格式转换（Gemma/Qwen/Llama JSON）与损坏 JSON 修复

## 适用场景

- Claude Code 用量达到 5 小时/周限额时继续本地工作
- API 余额不足时用本地模型接续未完成的编码任务
- 代码不出本机的离线开发环境

## 场景标签

`编码 Agent` `推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3512 --> 3747
    line [3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3728]
```

2026-11-25 3,531 → 2026-12-24 3,728（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `684a45e50d95` · [字段定义](../../DATASET.md)*
