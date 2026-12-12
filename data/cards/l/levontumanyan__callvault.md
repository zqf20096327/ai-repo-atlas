# levontumanyan/callvault

⭐ 6 · Swift · MIT · 推送 2026-12-08 · [GitHub](https://github.com/levontumanyan/callvault) · 个人维护

**把 iPhone 通话录音转为可搜索、分说话人、可备份的本地档案**

面向 macOS 终端的 CLI 工具：读取 Apple Notes 本地数据库（NoteStore.sqlite）中同步的 iPhone 通话录音，用 Apple Speech 框架在本机转录，并基于双声道录音区分本地/远程说话人，索引进 SQLite FTS5 支持全文检索与按时间/关键词无损截取音频片段；可通过 launchd 每晚自动转录并把音频与 SQLite 快照备份到 Google Drive 或自定义目录。纯 Swift 实现，仅依赖 Apple 系统框架。需要 macOS 14+ 与完全磁盘访问、语音识别等 TCC 权限。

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

- 读取 Apple Notes 本地数据库中的通话录音并本机转录（SFSpeechRecognizer）
- 双声道录音的说话人分离（You vs Remote）
- SQLite FTS5 全文检索与按关键词/时间戳无损音频截取
- launchd 每晚自动同步与备份，零第三方依赖

## 适用场景

- 在 Mac 终端全文搜索所有通话录音内容
- 本地归档并异地备份 iPhone 通话录音
- 按说话关键词截取通话片段

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: iOS 18+ saves phone call recordings directly into Apple Notes (`Call Recordings`) and syncs them to your Mac via iCl
> L67: - **On-Device Transcription**: Transcribes recordings locally using macOS `Speech` (`SFSpeechRecognizer`) with Neur
> L68: - **Dual-Track Speaker Diarization**: Uses the two-channel `.MOV` recording captured by iOS (Track 0 = local microp

## 星数曲线

```mermaid
xychart-beta
    title "levontumanyan/callvault 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-09 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a42be9785f45` · [字段定义](../../DATASET.md)*
