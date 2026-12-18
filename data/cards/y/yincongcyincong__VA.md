# yincongcyincong/VA

⭐ 109 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/yincongcyincong/VA) · 个人维护 · 中文 README

**给 AI agent 会话加上可语音交互的 3D 桌面形象**

开源桌面应用（macOS/Windows），为已运行的 Codex、Claude Code、DeepSeek Harness 会话提供悬浮 3D 头像：通过麦克风对话，头像朗读并展示回复，说话时可做动作。支持自带 VRM 模型、本地语音克隆、动作与表情自定义，Agent 可经 CLI 或 MCP 控制头像、拍照。另提供 AstrBot 与 OpenClaw 插件实现频道消息在桌面显示及头像自拍回传。默认头像基于 Hunyuan3D-2mv 本地重建，画廊模型预览图采用 CC BY-NC-SA 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入现有 Codex/Claude Code/DeepSeek Harness 会话，语音输入与朗读回复
- VRM 3D 头像支持骨骼动画、口型同步与表情，可自带模型
- CLI 与 MCP（va_start/va_say/va_selfie 等）供 Agent 控制头像与拍照
- AstrBot/OpenClaw 插件：频道消息桌面显示与头像自拍回传

## 适用场景

- 给本地运行的编码 agent 会话加一个会说话跳舞的桌面形象
- 通过语音与 AI agent 免手操作对话
- 让聊天机器人向群里发头像自拍图片

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: VA is an open-source desktop app for macOS and Windows that gives your AI agent a floating 3D avatar. Connect an exi
> L7: Bring your own 3D model, clone a voice locally, and customize actions and expressions. Agents can control the avatar

## 星数曲线

```mermaid
xychart-beta
    title "yincongcyincong/VA 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 5 --> 118
    line [14, 22, 30, 38, 48, 62, 80, 87, 91, 97, 107, 109, 109]
```

2026-12-03 14 → 2026-12-18 109（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `87f935139434` · [字段定义](../../DATASET.md)*
