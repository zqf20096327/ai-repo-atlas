# nicedreamzapp/claude-code-local

⭐ 3,624 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换本地模型继续工作的代理服务器**

本项目由一个 Python 代理服务器（proxy/server.py）构成：用 Apple MLX（Linux/Windows 用 llama.cpp）在本地运行开源模型，直接以 Anthropic Messages API 格式（含流式与工具调用解析修复）响应 Claude Code，从而无需 API key 与云端。附带的 keepgoing 脚本可在达到用量限制后于同一终端恢复上次 Claude Code 会话，可选接入 OpenRouter 免费云模型；安装脚本按机器内存自动选模型并生成桌面启动器；还提供 Doctor 诊断脚本、Native Engine 单文件终端编码 agent 及可选插件（语音/浏览器/手机等）。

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

- 以 Anthropic Messages API 格式直连 Claude Code，无需翻译层
- keepgoing 命令在同一终端恢复上次 Claude Code 会话
- 安装脚本按 Mac 内存（8GB–96GB+）自动匹配模型
- 修复工具调用 JSON 并复用 prompt cache

## 适用场景

- Claude Code 用量达到限制后在本地模型上继续同一任务
- 无网络或不愿将代码发往云端的离线编码环境
- 在小内存 MacBook 上运行适配的本地编码助手

## 场景标签

`编码 Agent` `推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L44: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L51:  01. What I built. The glue that makes local models usable inside Claude Code
> L56: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3354 --> 3648
    line [3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624]
```

2026-11-06 3,378 → 2026-12-06 3,624（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9be4db06b31b` · [字段定义](../../DATASET.md)*
