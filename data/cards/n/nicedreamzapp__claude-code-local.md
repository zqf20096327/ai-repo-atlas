# nicedreamzapp/claude-code-local

⭐ 3,728 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nicedreamzapp/claude-code-local) · [官网](https://nicedreamzapp.github.io/claude-code-local/) · 个人维护

**让 Claude Code 在用量耗尽后切换到本地模型继续工作**

一个本地代理服务器（proxy/server.py）：以 Anthropic Messages API 格式应答 Claude Code，把本地运行的模型（Mac 用 MLX，Linux/Windows 用 llama.cpp）接入 Claude Code 工作流，支持流式输出、各模型原生 tool-call 格式转换与乱码 JSON 修复，并复用 prompt 缓存。附带 keepgoing 命令在同一终端续接上次 Claude Code 会话、单文件终端编码 Agent、doctor 自检脚本与桌面启动器。安装脚本按机器内存自动选模型。面向已使用 Claude Code、想在用量限制后离线继续工作的开发者。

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

- 本地服务器直接说 Anthropic Messages API 格式，无需中间翻译层
- tool-call 格式转换与乱码 JSON 修复，支持流式输出与 prompt 缓存复用
- keepgoing 命令在同一项目续接上次 Claude Code 会话（本地或 OpenRouter 免费云模型）
- 安装脚本按 Mac 内存分档自动选模型（8GB 到 96GB+）

## 适用场景

- Claude Code 用量/限额用完后离线继续同一项目的编码工作
- 不希望代码离开本机的本地开发流程
- 通过附加组件接入语音、浏览器 Agent、手机控制等扩展

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L50: **In one sentence:** a small Python server (`proxy/server.py`) runs open AI models on your Mac's chip with Apple's 
> L62: - ⚡ **`proxy/server.py`**: the MLX server. Speaks the Anthropic Messages API with streaming, turns each model's own
> L66: - 🚀 **`install.sh`**, **`setup.sh`** and **`scripts/doctor.sh`**: check the Mac, pick a model that fits its memory,

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/claude-code-local 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3508 --> 3748
    line [3528, 3531, 3536, 3539, 3541, 3554, 3561, 3566, 3570, 3578, 3605, 3624, 3630, 3639, 3643, 3645, 3649, 3654, 3658, 3663, 3664, 3666, 3669, 3670, 3692, 3724, 3728]
```

2026-11-24 3,528 → 2026-12-23 3,728（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5f6cf35662d6` · [字段定义](../../DATASET.md)*
