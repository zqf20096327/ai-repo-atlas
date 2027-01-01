# yuzen9622/mm2t

⭐ 26 · Swift · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/yuzen9622/mm2t) · [官网](https://mm2t.yuzen.dev/en) · 个人维护 · 中文 README

**macOS 菜单栏会议录制器：生成带说话人标注的转录与摘要**

运行于 macOS 菜单栏的会议录制应用，直接在本地录制系统音频（无机器人入会、无屏幕录制），支持 Google Meet、Teams、Zoom、Webex 的会议检测与自动开始/结束录制。转录后生成转录、清洗转录、按人要点、摘要四种视图，本地运行说话人识别并保存声纹。用户可选本地模型、mm2t 云套餐、自托管转录服务器或自带 API key 的第三方服务分别承担实时字幕、转录、摘要。安装方式为 GitHub Releases 下载 DMG，要求 macOS 14.2+。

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

- 无机器人入会，本地录制，说话人识别与声纹保存均在本地运行
- 转录、清洗转录、按人要点、带时间戳摘要四种输出视图
- 转录/摘要/实时字幕可分别选择本地模型、云套餐、自托管服务器或自带 API key
- 转录服务器以 Docker 镜像提供，基于 faster-whisper 运行 Breeze-ASR-25

## 适用场景

- 线上会议中实时查看字幕、会后获得带说话人标注的转录与摘要
- 针对台湾中文及中英混合语音使用自托管 GPU 转录服务器
- 录制会议后按参会人检索要点并向 AI 助手询问历史决定

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14:  A meeting recorder that lives in your Mac's menu bar. Follow live captions during a meeting and review a speaker-l
> L60: Your Mac stores recordings, voiceprints, and meeting notes, and matches voiceprints locally. You can choose a servi

## 星数曲线

```mermaid
xychart-beta
    title "yuzen9622/mm2t 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-14", "2026-12-16", "2027-01-01"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-03 23 → 2027-01-01 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c380ce4365ce` · [字段定义](../../DATASET.md)*
