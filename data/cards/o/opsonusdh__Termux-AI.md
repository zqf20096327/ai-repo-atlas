# opsonusdh/Termux-AI

⭐ 31 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/opsonusdh/Termux-AI) · 个人维护

**在 Termux 上运行的模块化自主 AI agent，提供终端聊天与工具执行**

面向 Android Termux 环境的 Python 编写的 agent，完全在本机运行，推理依赖免费云端 LLM API。终端聊天循环支持 /agent 直连模式与 Supervisor→Worker→Critic 项目任务循环，提供工具调用、持久会话记忆、Flask 浏览器界面（SSE 流式与 WebSocket）、语音输入输出（Termux-STT/edge-tts）、WhatsApp 与 Google 插件、MCP 服务器管理、权限门与错误自动切换模型等机制。语音与浏览器等部分依赖为可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端聊天与 /agent 模式（含 Supervisor→Worker→Critic 自动循环）
- Flask 浏览器界面：SSE 流式回复、会话库、附件与沙盒 HTML 实时预览
- 语音输入（Termux-STT）与语音输出（云语音轮换 + edge-tts 回退）
- 插件与 MCP 服务器管理、权限门（off/semi/full/full-trust）

## 适用场景

- 在 Android 手机 Termux 里运行可执行 shell 命令的编码/调试 agent
- 通过浏览器界面在局域网内远程使用手机上的 agent 会话
- 用语音免手操作完成多步骤任务
- 接入 WhatsApp 或 Google 邮件/日历/云端盘作为 agent 触发渠道

## 场景标签

`聊天机器人` `AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: A modular, self-correcting autonomous AI agent for Termux. Orion runs entirely on-device, uses free cloud LLM APIs f
> L54: `python core` starts the chat loop. `/agent` enables a persistent direct-agent conversation for coding, debugging, 

## 星数曲线

```mermaid
xychart-beta
    title "opsonusdh/Termux-AI 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 29, 30, 31, 31]
```

2026-12-05 26 → 2027-01-01 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `3227bc2e6b05` · [字段定义](../../DATASET.md)*
