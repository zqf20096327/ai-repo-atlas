# nicedreamzapp/claude-code-local

⭐ 3,692 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在额度用尽后接本地模型继续工作的代理服务器**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式响应 Claude Code 请求，后端接 Apple MLX（Mac）或 llama.cpp（Linux/Windows）运行的本地开源模型，无需 API key。附带的 keepgoing 命令可在退出 Claude Code 后恢复上一段对话到本地或免费云模型；setup 脚本按内存选择模型；doctor 脚本做环境体检。要求 Apple Silicon 或 PC、Python 3.12、Claude Code，8 GB 内存即可运行小模型。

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

- 服务器直接讲 Anthropic API 格式，中间无需转换层
- 自动把各家模型工具调用格式转译为 Claude Code 工具调用并修复损坏 JSON
- keepgoing 命令在原终端恢复上一段 Claude Code 对话
- 安装脚本按 Mac 内存自动选择适配模型

## 适用场景

- Claude Code 用量达到 5 小时或每周限额时继续编码
- 在无网/离线环境下使用 Claude Code 工作流
- 代码不出本机的隐私场景开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L64: - 🏎️ **`agent/agent.py`**: the Native Engine, a one-file terminal coding agent with a short fixed system prompt so 

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3509 --> 3708
    line [3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692]
```

2026-11-22 3,525 → 2026-12-21 3,692（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f6e374763dda` · [字段定义](../../DATASET.md)*
