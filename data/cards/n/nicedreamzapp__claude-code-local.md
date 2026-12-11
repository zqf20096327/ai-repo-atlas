# nicedreamzapp/claude-code-local

⭐ 3,643 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上继续运行的代理服务器**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式响应 Claude Code，把本地运行的开放模型（Mac 上经 Apple MLX，Linux/Windows 上经 llama.cpp）接入 Claude Code 工作流，无需 API key。附带工具调用 JSON 修复、prompt cache 复用、keepgoing 会话续接命令、按内存自动选型的安装脚本、doctor 体检脚本及语音/浏览器/手机等附加组件安装选项。面向用尽 Claude 用额后想在本机继续编码的开发者。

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

- 代理服务器直接以 Anthropic Messages API 格式对接 Claude Code，支持流式输出与工具调用格式转换
- keepgoing 命令在本机或 OpenRouter 免费云端模型上续接上一次 Claude Code 会话
- 安装脚本按 Mac 内存自动选择模型（8 GB 到 96 GB+ 分档）
- 提供 voice、browser、phone、remote 等附加组件的一行安装

## 适用场景

- Claude Code 用额用尽或触发限流时，在同一项目里切换到本地模型继续工作
- 离线或隐私要求下让 Claude Code 全流程在本机运行
- 在 8/16 GB 小内存 Mac 上配置能读图、改文件、跑命令的本地编码助手

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L44: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L51:  01. What I built. The glue that makes local models usable inside Claude Code
> L56: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3480 --> 3657
    line [3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3643]
```

2026-11-12 3,494 → 2026-12-11 3,643（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `84d318aa96b4` · [字段定义](../../DATASET.md)*
