# micooz/ossia

⭐ 53 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 个人维护 · 中文 README

**开源乐谱编辑器，通过 MCP 让 AI agent 创建、编辑、转录乐谱**

面向作曲者、编曲者、教师与记谱用户的 macOS/Windows 乐谱编辑器，本体用 Rust 编写。核心机制是一键连接本地 AI agent（MCP 协议），由 agent 创建、编配、分析、修改乐谱；软件提供乐谱库、播放练习（循环、变速、节拍器）、标注与触屏浏览。乐谱识别（OMR）与音频转录依赖可选的本地或在线模型服务，音频转录为实验功能且多数模型不支持 Intel Mac。安装包未签名，macOS 未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 一键连接 Codex、Claude Code 等 agent，$ossia 指令驱动乐谱任务
- 导入 MusicXML、MIDI、PDF、图片，支持本地或在线 OMR 识别
- 音频转录为草稿乐谱（MuScriptor、Piano Transcription 等可选服务）
- 导出 PDF、PNG、SVG、MusicXML、MIDI、WAV，含 LilyPond 引擎

## 适用场景

- 让 agent 按描述创建或编配乐谱并导出 MusicXML
- 把乐谱图片/PDF 识别为可编辑乐谱并核对修正
- 把录音转成草稿乐谱再人工校对
- 循环选段、调节速度配合节拍器练习

## 场景标签

 · 领域:音乐/记谱工具

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L21: Ossia connects to popular AI agents with one click (see Connect an agent for the full list). It also lets you:
> L133: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8 --> 57
    line [12, 15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51, 53]
```

2026-11-26 12 → 2026-12-25 53（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d81cc38a1637` · [字段定义](../../DATASET.md)*
