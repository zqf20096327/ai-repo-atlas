# innovatorved/realtime-interview-copilot

⭐ 148 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/innovatorved/realtime-interview-copilot) · [官网](https://vedgupta.in/projects/realtime-interview-copilot-desktop/) · 个人维护

**带本地密钥的实时面试助手桌面应用：转录系统音频并生成回答**

Electron 桌面应用，捕获系统音频实时转写，基于转写文本或屏幕截图生成回答，提供 VAD 检测说话人停顿后的自动回答、整场会话记忆、一键总结、画中画悬浮条与屏幕共享隐藏。AI 与语音识别请求由用户自备 API 密钥（BYOK），密钥以 AES-256-GCM 本地加密存储。使用前需 SSO 登录并等待管理员人工批准；提供 macOS（Homebrew）与 Windows（WinGet）安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时系统音频转写与免手动自动回答（VAD 停顿检测）
- BYOK：API 密钥 AES-256-GCM 本地加密，仅存于主进程
- OS 级全局快捷键操控，不抢浏览器焦点
- 屏幕共享隐藏与画中画紧凑悬浮条

## 适用场景

- 在线面试中实时获取问题回答
- 会后一键生成通话结构化纪要
- 使用自有 OpenAI 兼容密钥或本地运行时控制成本

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Desktop app for live interview assistance. Captures system audio, transcribes speech in real time, and answers quest
> L79: - **AI Provider** — Choose **OpenAI** or **OpenAI-Compatible** (works with any OpenAI-format API or local runtime),
> L95: - **Hands-Free Auto-Answer** — Toggle **Auto-Answer** (`OFF` / `ON`) in Full or Compact mode to detect when the spe

## 星数曲线

```mermaid
xychart-beta
    title "innovatorved/realtime-interview-copilot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-23", "2027-01-02"]
    y-axis "stars" 142 --> 148
    line [143, 145, 146, 147, 147]
```

2026-12-04 143 → 2027-01-02 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b02e0e8be6d8` · [字段定义](../../DATASET.md)*
