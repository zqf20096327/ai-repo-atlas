# nicedreamzapp/claude-code-local

⭐ 3,744 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量用尽后切到本地模型继续工作**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式（含流式输出）应答 Claude Code，并将在 Apple MLX 或 llama.cpp 上运行的本地开源模型接入 Claude Code，无需 API key 与云端。附带 keepgoing 命令在同一终端续接上一次 Claude Code 会话（可选 OpenRouter 免费云模型）、单文件终端编码 Agent Native Engine、Doctor 自检脚本（--fix/--report）与 Desktop 双击启动器；安装脚本按 Mac 内存自动选择模型档位，8/16 GB 小内存机器建议单步请求。支持 Mac/Linux/Windows。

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

- 代理服务器直接说 Anthropic API 语言，将各模型自有 tool-call 格式转为 Claude Code 工具调用并修复损坏的 tool JSON
- keep going 在同一终端续接上次 Claude Code 会话，可选免费云模型或本机模型
- 按 Mac 内存（8GB–96GB+）自动挑选并下载适配的模型档位
- Doctor 脚本检查 Claude Code、模型服务器、模型文件、Python 与 llama.cpp 并支持 --fix

## 适用场景

- Claude Code 撞到 5 小时/每周用量限制后继续当前任务
- 代码不出本机的离线开发环境
- 在 16 GB MacBook 上让 Claude Code 接本地小模型工作

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L57: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L163: - 🍎 A Mac with **Apple Silicon** (M1 or newer). On Linux or Windows, see below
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `02108a4a7c8b` · [字段定义](../../DATASET.md)*
