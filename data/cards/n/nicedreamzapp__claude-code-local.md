# nicedreamzapp/claude-code-local

⭐ 3,578 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在本地模型上继续运行的 MLX/llama.cpp 代理服务器**

一个 Python 代理服务器（proxy/server.py），以 Anthropic Messages API 格式应答 Claude Code，将本地模型（macOS 上经 Apple MLX，Linux/Windows 上经 llama.cpp）接入 Claude Code，使会话在用量限额用尽后可切换到本地模型继续。提供 keepgoing 命令恢复上一段 Claude Code 会话、按 Mac 内存自动选型的模型表、工具 JSON 修复与 prompt cache 复用，以及 doctor 自检脚本与桌面启动器。安装脚本一条命令完成，需 Apple Silicon（M1+）或 Linux/Windows。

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

- 代理服务器直接说 Anthropic API 格式，无需中间转换层
- keepgoing：exit 后用本地或免费云模型恢复同一段 Claude Code 会话
- 按内存自动选型：8GB 到 96GB+ 共 5 档模型（Qwen/Gemma 系列）
- 附 doctor 自检、tool-call 解析测试与终端 coding agent（Native Engine）

## 适用场景

- Claude Code 用量限额触发后继续在同一项目里工作
- 无 API key、离线环境下使用 Claude Code 的编码流程
- 在小内存 MacBook 上以量化模型跑编码任务

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L46: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L58: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L61: - 🔋 **`bin/keepgoing`** + `bin/keepgoing.py`: finds your last Claude Code conversation in this folder and resumes i

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3358 --> 3598
    line [3401, 3402, 3378, 3486, 3491, 3494, 3499, 3501, 3510, 3514, 3520, 3522, 3524, 3525, 3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578]
```

2026-11-01 3,401 → 2026-12-04 3,578（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `b782b22bab1c` · [字段定义](../../DATASET.md)*
