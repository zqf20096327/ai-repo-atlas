# nicedreamzapp/claude-code-local

⭐ 3,639 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**给 Claude Code 用户的本地模型代理：用量用尽后免费离线继续**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX（Mac）或 llama.cpp（Linux/Windows）在本机运行开源模型，并以 Anthropic Messages API 格式响应 Claude Code，使其无需云端与 API key 即可工作；提供工具调用 JSON 修复、提示缓存复用、按内存自动选模型、`keep going` 恢复上一段 Claude Code 会话等机制。附一键安装脚本、doctor 体检脚本、桌面启动器及语音/浏览器/手机等可选插件。限制：本地模型非 Claude Opus，小内存机器需逐步请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接以 Anthropic Messages API 格式响应，中间无翻译层
- 按 Mac 内存自动选择模型（8 GB 至 96 GB+ 分档）
- keep going 恢复上一段 Claude Code 会话，支持本地或 OpenRouter 免费云模型
- 带 doctor 体检脚本与可选语音/浏览器/手机插件

## 适用场景

- Claude Code 用量限额或额度耗尽时离线继续同一项目
- 无 API key 环境下保持代码不出本机
- 在 8–16 GB 小内存 Mac 上运行代码助手

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L44: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L51:  01. What I built. The glue that makes local models usable inside Claude Code
> L56: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3472 --> 3644
    line [3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3630]
```

2026-11-08 3,486 → 2026-12-08 3,630（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e23b001c08a1` · [字段定义](../../DATASET.md)*
