# micooz/ossia

⭐ 58 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 个人维护 · 中文 README

**AI 原生乐谱编辑器：通过 agent 创建、转写、编曲与练习乐谱**

基于 Rust 与 LilyPond 引擎的桌面乐谱软件，提供乐谱库、记谱、播放练习、批注与导入导出（MusicXML/MIDI/PDF/PNG/SVG/WAV）。核心机制是通过 MCP 与本地 AI agent 一键连接，用户在对话中以 $ossia 或 /ossia 指令驱动 agent 创建、编配、分析乐谱；乐谱图片/PDF 转写依赖可配置的本地或在线 OMR 模型服务（Audiveris、copista、homr 等），音频转写为实验性功能，多数转写模型不支持 Intel Mac。安装包未签名，macOS 未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 一键检测并连接 10 种 agent，其他 agent 可手动配置 MCP 与 Skill
- 支持乐谱图片/PDF 的本地或在线 OMR 转写，以及实验性音频转 MIDI/乐谱
- 导入 MusicXML、MIDI、PDF、图片，导出 PDF/PNG/SVG/MusicXML/MIDI/WAV
- 乐谱库、版本历史与导入原件全部本地存储（~/.ossia）

## 适用场景

- 和 agent 对话创建或编配乐谱、转成简谱或吉他谱
- 把乐谱图片或 PDF 导入后让 agent 校对修正
- 把录音转成草稿乐谱再人工核对节奏与音高
- 循环播放选段、调速开节拍器练习乐句

## 场景标签

 · 领域:音乐/乐谱软件

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L21: Ossia connects to popular AI agents with one click (see Connect an agent for the full list). It also lets you:
> L123: Ossia can detect and connect these agents directly:

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 62
    line [16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51, 53, 57, 58]
```

2026-11-28 16 → 2026-12-27 58（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a053f64d684` · [字段定义](../../DATASET.md)*
