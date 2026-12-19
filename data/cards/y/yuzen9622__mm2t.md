# yuzen9622/mm2t

⭐ 26 · Swift · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/yuzen9622/mm2t) · [官网](https://mm2t.yuzen.dev/en) · 个人维护 · 中文 README

**macOS 菜单栏会议录制与转写总结工具**

常驻 macOS 菜单栏的会议录制应用：检测到 Google Meet、Teams、Zoom、Webex 会议时提示录制，结束后生成带说话人标签的转写、清洗稿、分人要点与总结四类视图。说话人识别在本地运行，支持声纹保存；录制、声纹与笔记存储在本机。转写与总结可分别选择云服务、本地模型或自托管服务器；付费订阅提供云实时字幕与协作房间。需 macOS 14.2+，通过 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 bot 入会，本地直接录制系统音频与麦克风双轨
- 说话人识别与声纹匹配本地运行
- 转写/总结可配置本地模型、自托管服务器或多家云服务
- AI 助手回答历史决策问题并引用转写原文

## 适用场景

- 线上会议自动录制并生成带说话人标签的纪要
- 自定义 API key 选择转写与总结服务商
- 用 NVIDIA GPU 自托管转写服务器处理中文会议音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14:  A meeting recorder that lives in your Mac's menu bar. Follow live captions during a meeting and review a speaker-l
> L60: Your Mac stores recordings, voiceprints, and meeting notes, and matches voiceprints locally. You can choose a servi
> L91: In the development build, open **Settings → Models and services** to configure post-meeting transcription and summa

## 星数曲线

```mermaid
xychart-beta
    title "yuzen9622/mm2t 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-11-20 21 → 2026-12-19 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1e3ca3562d78` · [字段定义](../../DATASET.md)*
