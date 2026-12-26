# micooz/ossia

⭐ 57 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 个人维护 · 中文 README

**通过 AI agent 创建和编辑乐谱的开源乐谱编辑器**

面向 macOS 与 Windows 的开源乐谱编辑器（GPL-3.0-or-later），支持独奏/合奏谱与简谱编写、乐谱与音频导入、PDF/PNG/SVG/MusicXML/MIDI/WAV 导出、播放练习（循环、节拍器、变速）、批注与局域网分享。核心机制是通过 MCP 与本机 AI agent 集成：可自动检测并连接多款 agent，也可按指南手动配置；乐谱识别（OMR）与音频转录依赖可选的本地或在线模型服务，转录结果需人工校对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 一键检测并连接本机 agent，支持手动配置其他 agent
- 导入 MusicXML/MIDI/PDF/乐谱图像，可选本地或在线 OMR 识别
- 实验性音频转录：多乐器/钢琴音频转 MIDI 并生成可读乐谱
- 支持循环播放、节拍器、变速练习与乐谱版本历史

## 适用场景

- 让 agent 帮我创建、编配乐谱或转成吉他谱/简谱
- 把乐谱图片或 PDF 导入并让 agent 校对修正
- 把录音转成草稿乐谱再调整速度与排版
- 在乐谱上循环选段、开节拍器做练习

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L116: ### 2. Connect an agent
> L136: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 61
    line [15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51, 53, 57]
```

2026-11-27 15 → 2026-12-26 57（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3751a1d59f5c` · [字段定义](../../DATASET.md)*
