# pantafive/stenografista

⭐ 14 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/pantafive/stenografista) · [官网](https://stenografista.com) · 个人维护

**macOS 本地通话录音应用：转录、说话人标注与摘要全程离线**

一款 macOS 通话记录应用：检测到 Zoom/Telegram/Discord/浏览器会议使用麦克风时询问是否录音，双方声音分轨保存，通话后生成分轮次带说话人与时间的转录及按主题的本地模型摘要。转录模型可选 Whisper/Parakeet/GigaAM 共 5 种，支持多语言识别、声纹重识别命名说话人、历史检索与点击时间回放。需 Apple silicon 与 macOS 14.2+，模型首次下载约 6 GB；可选开放本地 MCP 服务器供 AI agent 读写转录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录音、转录、说话人区分、摘要全部在本机运行，无账号无参会机器人
- 5 种可选转录模型，附 FLEURS 基准多语言词错率对照表
- 声纹记忆：命名说话人后再次通话时按匹配度建议身份
- 内置本地 MCP 服务器，Claude Code/Cursor 等 agent 可搜索、转录并回写修正

## 适用场景

- 给线上会议自动生成带说话人标注的纪要与摘要
- 处理大量俄语通话记录（GigaAM 模型针对俄语场景）
- 让本地 AI agent 检索历史通话并批量修正术语
- 导入已有音视频文件离线转录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Free, open-source meeting notes for Mac: your calls recorded, transcribed with speaker labels and summarized on your
> L121: Recording, transcription, speaker recognition, summaries and titles run on your Mac. There is no account, the app 
> L102: Agents have no access until you turn it on in Settings › AI Agents. The connection works only on your Mac and need

## 星数曲线

```mermaid
xychart-beta
    title "pantafive/stenografista 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 12, 13, 14, 15, 14, 14]
```

2026-12-05 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b63a8d5a6458` · [字段定义](../../DATASET.md)*
