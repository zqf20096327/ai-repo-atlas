# nicedreamzapp/claude-code-local

⭐ 3,566 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换到本地模型继续编程**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX 在本机运行开源模型，并以 Anthropic Messages API 格式（含流式与工具调用 JSON 解析修复）直接应答 Claude Code，无需 API key。附带 keepgoing 命令在上次 Claude Code 会话处续接本地或免费云模型、单文件终端编码 Agent、doctor 环境自检脚本，以及语音/浏览器/手机等可选附加组件。安装脚本按机器内存自动选模型；Mac 走 MLX，Linux/Windows 走 llama.cpp；不支持 Docker 部署方式，README 未提及。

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

- MLX 服务器直接讲 Anthropic Messages API，无需中间翻译层
- keepgoing 命令续接上次 Claude Code 会话到本地或 OpenRouter 免费云模型
- setup.sh 按内存自动选型：8GB 到 96GB+ 分五档（Qwen 3.5 2B 至 Qwen 3.8 27B）
- doctor 脚本检查 Claude Code、模型服务、Python、llama.cpp 等组件

## 适用场景

- Claude Code 用量到限或额度用完时，本地离线继续同一会话编程
- 无 API key 的离线环境运行 Claude Code 工作流
- 按本机内存自动配置合适的本地编码模型

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L46: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L53:  01. What I built. The glue that makes local models usable inside Claude Code
> L58: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 3360 --> 3584
    line [3394, 3398, 3401, 3402, 3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566]
```

2026-10-30 3,394 → 2026-12-02 3,566（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `bbd6d9601ceb` · [字段定义](../../DATASET.md)*
