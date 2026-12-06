# innovatorved/realtime-interview-copilot

⭐ 143 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/innovatorved/realtime-interview-copilot) · [官网](https://vedgupta.in/projects/realtime-interview-copilot-desktop/) · 个人维护

**面试实时 AI 助手桌面应用：转录系统音频并自动生成回答**

面向 macOS 与 Windows 的 Electron 桌面应用，捕获系统音频实时转录，基于转录内容或截图生成面试回答；用户自带 API key（BYOK），密钥本地加密、请求直连所选服务商，后端仅处理登录、账号审批、可选云笔记与匿名用量统计。功能包括 VAD 自动检测提问并作答、简历/笔记置顶与会话摘要记忆、系统音频捕获与按键说话、画中画悬浮条与屏幕共享隐藏。通过 Homebrew 与 WinGet 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VAD 自动检测提问结束并自动生成回答，也可对任意转录行手动作答
- BYOK：请求从本机直连服务商，API key 本地加密存储
- 系统音频直接捕获（macOS 无需虚拟声驱），支持截图附加提问
- 会话记忆：简历置顶、历史自动摘要、逐条浏览过往答案

## 适用场景

- 远程面试时实时获得基于转录的问题回答
- 会议/交流场景中借助转录与 Ask AI 辅助表达
- 使用自有 OpenAI 格式 API key 或本地运行时接入模型

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Desktop app for live interview assistance. Captures system audio, transcribes speech in real time, and answers quest
> L38: - **LLM** — Choose OpenAI or OpenAI-Compatible (works with any OpenAI-format API or local runtime), enter your key 
> L45: - **Hands-Free Auto-Answer** — Toggle Auto in Copilot or Compact mode to detect when the interviewer finishes speak

## 星数曲线

```mermaid
xychart-beta
    title "innovatorved/realtime-interview-copilot 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 131 --> 144
    line [133, 134, 132, 137, 138, 139, 142, 143, 143]
```

2026-10-30 133 → 2026-12-06 143（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `69a320056765` · [字段定义](../../DATASET.md)*
