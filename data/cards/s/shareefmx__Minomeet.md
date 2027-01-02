# shareefmx/Minomeet

⭐ 52 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shareefmx/Minomeet) · [官网](https://www.minomeet.in/) · 个人维护

**给开会者的本地优先桌面会议助手：录制转写并生成纪要**

隐私优先、无会议机器人的桌面会议助手，支持 macOS/Windows/Linux：捕获麦克风与系统音频进行无机器人录制，内置 Parakeet 与 Whisper 引擎在本机转写；将转写文本按模板生成结构化会议纪要，起草跟进邮件，并支持对历史会议进行基于本地库的问答。摘要引擎可选内置本地模型或 API Key 模式接入外部云端服务。数据存储于本地 SQLite，导出 PDF/DOCX/Markdown。提供各平台安装包与 SHA-256 校验，未购买 Apple 公证与 Windows 签名证书，首启可能遇到系统警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无机器人本地捕获麦克风与系统音频（Zoom/Meet/Teams 等）
- Parakeet 与 Whisper 引擎在本机离线转写
- 内置 Qwen/Gemma 本地模型或 7 个外部提供商的 BYOK 摘要
- PDF/DOCX/Markdown 导出与 5 个 MOM 模板，本地 SQLite 存储

## 适用场景

- 录制 Zoom/Meet/Teams 会议并自动生成会议纪要
- 从会议纪要起草跟进邮件再自行编辑发送
- 对过往会议记录提问，获取有出处的答案
- 跨语言会议的字幕与语音翻译

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: **A privacy-first, bot-free desktop meeting assistant for macOS, Windows, and Linux.**
> L74: Minomeet helps you record live calls or import audio/video recordings, transcribe locally on your device, structure
> L88:  Live Transcript Draft: Parakeet or Whisper shows timestamped recognized words during recording, then settles each 

## 星数曲线

```mermaid
xychart-beta
    title "shareefmx/Minomeet 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 56
    line [3, 7, 12, 13, 14, 17, 18, 19, 20, 45, 52, 52]
```

2026-12-17 3 → 2027-01-02 52（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `87df6c654ff6` · [字段定义](../../DATASET.md)*
