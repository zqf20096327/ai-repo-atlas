# nicedreamzapp/claude-code-local

⭐ 3,561 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上离线运行的代理服务器**

一个 Python 代理服务器（proxy/server.py），用 Apple MLX 或 llama.cpp 在本地运行开源模型，并以 Anthropic Messages API 格式响应 Claude Code，使其在用量达限或离线时继续工作，无需 API key。组件包括工具调用格式转换与 JSON 修复、缓存复用、终端编码 Agent（Native Engine）以及 keepgoing 会话续接脚本；安装脚本按内存自动选型，支持 Mac/Linux/Windows，并提供语音、浏览器、手机等附加组件。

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

- 代理服务器直接说 Anthropic Messages API，支持流式与工具调用格式转换
- keepgoing 命令在同一项目上续接 Claude Code 会话到本地或免费云端模型
- 按 Mac 内存分档自动选择模型（8GB 到 96GB+）
- 附 Doctor 自检脚本与语音、浏览器、远程等可选附加组件

## 适用场景

- Claude Code 用量达限时在本地模型上继续同一会话
- 无网络或不愿数据出机的环境下用 Claude Code 写代码
- 按机器内存自动配置合适的本地编码模型

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L46: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L53:  01. What I built. The glue that makes local models usable inside Claude Code
> L61: - 🔋 **`bin/keepgoing`** + `bin/keepgoing.py`: finds your last Claude Code conversation in this folder and resumes i

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3360 --> 3579
    line [3388, 3389, 3394, 3398, 3401, 3402, 3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561]
```

2026-10-28 3,388 → 2026-11-30 3,561（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `646c899612b6` · [字段定义](../../DATASET.md)*
