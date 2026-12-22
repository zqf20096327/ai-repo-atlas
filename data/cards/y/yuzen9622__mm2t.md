# yuzen9622/mm2t

⭐ 26 · Swift · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/yuzen9622/mm2t) · [官网](https://mm2t.yuzen.dev/en) · 个人维护 · 中文 README

**macOS 菜单栏会议录音与转写摘要工具**

常驻 macOS 菜单栏的会议记录应用：检测 Google Meet/Teams/Zoom/Webex 会议并自动录制系统音频，不加入机器人、不录屏。会后生成分说话人转写、清理转写、按人要点与带时间戳的摘要四类视图；说话人识别与声纹匹配在本机运行。转写与摘要可分别选择本地模型、云服务或自托管转写服务器（faster-whisper 运行 Breeze-ASR-25，提供 Docker 镜像），API key 存于 macOS Keychain。AGPL-3.0 许可，支持 Standard/Pro 订阅协作房间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无机器人入会：本机录制，支持 Meet/Teams/Zoom/Webex 自动检测与结束倒计时
- 本地说话人识别与可保存声纹，远程与本地音频分轨
- 四种会后面板：转写/清理转写/按人要点/带时间戳摘要，可导出 .docx
- 支持自托管转写服务器（NVIDIA GPU + faster-whisper，Docker 镜像）

## 适用场景

- 开会时专注讨论，会后查看带说话人标签的纪要与行动项
- 向 AI 助手询问过往会议决策并跳转到引用原文
- 自建 GPU 转写服务器处理台式中文与中英混说

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14:  A meeting recorder that lives in your Mac's menu bar. Follow live captions during a meeting and review a speaker-l
> L60: Your Mac stores recordings, voiceprints, and meeting notes, and matches voiceprints locally. You can choose a servi
> L120: If you have a machine with an NVIDIA GPU, you can host your own transcription server. Audio travels only between y

## 星数曲线

```mermaid
xychart-beta
    title "yuzen9622/mm2t 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-22"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-23 22 → 2026-12-22 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d238cbd1210c` · [字段定义](../../DATASET.md)*
