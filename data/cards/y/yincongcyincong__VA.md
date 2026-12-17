# yincongcyincong/VA

⭐ 109 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/yincongcyincong/VA) · 组织维护 · 中文 README

**给本地 AI agent 会话加上可语音交互的 3D 桌面虚拟形象**

开源桌面应用（macOS/Windows），为已连接的 Codex、Claude Code 或 DeepSeek Harness 会话提供悬浮 3D 头像：麦克风对话、朗读回复、说话时附带动作与表情，支持口型同步。可自带 VRM 模型、本地克隆声音、自定义动作；agent 可通过 CLI 或 MCP 控制头像动作与拍照，并可经 AstrBot/OpenClaw 插件将回复展示到桌面并回传头像自拍。默认头像使用 Hunyuan3D 本地重建；macOS 部分功能依赖 Swift 辅助组件与特定系统版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接现有 Codex/Claude Code/DeepSeek Harness 会话，语音输入并朗读回复
- VRM 模型支持骨骼动画、口型同步与表情，可更换第三方模型
- CLI 与 MCP 工具（va_act/va_say/va_photo 等）供 agent 控制头像
- 提供 AstrBot 与 OpenClaw 插件，支持频道消息展示与头像自拍回传

## 适用场景

- 给本地编程 agent 会话配一个能对话、会做动作的桌面 3D 形象
- 通过 MCP 让 agent 拍摄头像自拍并发回聊天频道
- 本地克隆声音并自定义虚拟形象的语气与动作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: VA is an open-source desktop app for macOS and Windows that gives your AI agent a floating 3D avatar. Connect an exi
> L7: Bring your own 3D model, clone a voice locally, and customize actions and expressions. Agents can control the avatar

## 星数曲线

```mermaid
xychart-beta
    title "yincongcyincong/VA 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5 --> 118
    line [14, 22, 30, 38, 48, 62, 80, 87, 91, 97, 107, 109, 109]
```

2026-12-03 14 → 2026-12-17 109（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `6844f43c5978` · [字段定义](../../DATASET.md)*
