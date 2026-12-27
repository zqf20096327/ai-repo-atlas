# nicedreamzapp/claude-code-local

⭐ 3,734 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量超限后继续用本地模型干活的代理服务器**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Linux/Windows 用 llama.cpp）在本机运行开源模型，并以 Anthropic Messages API 格式（含流式与工具调用 JSON 修复）响应 Claude Code，使其无需 API key、无云依赖地继续工作。附带单文件终端编码 Agent Native Engine、`keep going` 会话恢复工具（可切到 OpenRouter 免费云模型）、按内存选型的安装脚本与 Doctor 自检。要求 Apple Silicon Mac（M1+）或 Linux/Windows，8 GB 内存起步可用。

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

- 代理服务器直接说 Anthropic API 格式，中间无需转换层
- 将各家模型自身工具调用格式（Gemma/Qwen/Llama JSON）转为 Claude Code 工具调用
- keep going 命令在同终端恢复上次 Claude Code 会话，支持免费云与本地模型
- 安装脚本按内存选型（8GB 起提供分档模型表）

## 适用场景

- Claude Code 触发 5 小时/周用量上限时继续在本地干活
- 代码不出本机的离线编程场景
- 在同一项目同一会话中无缝切换本地与云模型

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L57:  01. What I built. The glue that makes local models usable inside Claude Code
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3522 --> 3754
    line [3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728, 3731, 3735, 3734]
```

2026-11-28 3,541 → 2026-12-27 3,734（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `30f0b4349589` · [字段定义](../../DATASET.md)*
