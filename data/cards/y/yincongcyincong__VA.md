# yincongcyincong/VA

⭐ 48 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yincongcyincong/VA) · 个人维护 · 中文 README

**让 Agent 会话通过桌面 3D 角色语音互动的应用**

VA 是一款 macOS/Windows 开源桌面应用，把 Codex、Claude Code、DeepSeek Harness 等本地 Agent 会话绑定到悬浮 3D 角色：麦克风输入消息，角色以字幕和朗读呈现回复，并可播放动作。支持导入 PMX/VRM/GLB/FBX/OBJ 模型、自定义动作与表情、复刻音色（ZipVoice/GPT-SoVITS/CosyVoice2 等），提供 CLI 与 MCP 工具（va_start/va_photo 等）供智能体操控角色与拍照，还可接入 AstrBot/OpenClaw 在桌面展示机器人频道回复。发布页提供安装包；源码运行需 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 绑定本地 Agent 会话，语音识别输入并朗读回复
- 支持导入 PMX/VRM/GLB/glTF/FBX/OBJ 模型，含骨骼检测与预查
- 提供 CLI 与 MCP 工具（va_doctor/va_photo/va_selfie 等）供智能体操控角色
- 接入 AstrBot/OpenClaw 与豆包客户端，支持通话字幕与口型

## 适用场景

- 让 Codex/Claude Code 会话以桌面 3D 角色形式与我语音对话
- 导入自己的 VRM/PMX 模型当桌面助手并自定义动作
- 让机器人把频道回复投到桌面角色旁并发回角色自拍

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: VA 是一款支持 macOS 和 Windows 的开源桌面应用，让 Codex、Claude Code 和 DeepSeek Harness 等 Agent 会话通过悬浮的 3D 角色与你互动。绑定已有会话后，你可以用麦克风发消息
> L255: - **本地 Agent** 支持 Codex、Claude Code、DeepSeek Harness、OMP、Antigravity 或自定义 Agent。先选择 Agent 并保存工作目录，留空时使用 VA 启动目录。
> L175: - **MCP 客户端**可添加名为 `va-desktop` 的本机 stdio 服务，命令填 `va`，参数填 `["mcp"]`。若客户端有独立 PATH，用 `va` 的绝对路径，或用 Node.js 绝对路径作为命令并

## 星数曲线

```mermaid
xychart-beta
    title "yincongcyincong/VA 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11 --> 51
    line [14, 22, 30, 38, 48]
```

2026-12-03 14 → 2026-12-07 48（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `0eb5df51262f` · [字段定义](../../DATASET.md)*
