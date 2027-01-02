# micooz/ossia

⭐ 61 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 组织维护 · 中文 README

**AI 时代的开源乐谱编辑器，通过 MCP 让 agent 创建/转录乐谱**

面向 macOS 与 Windows 的开源乐谱编辑器（Rust 实现，GPL-3.0+），可连接用户已有的 AI agent（MCP 协议）协作创建、编配、练习乐谱。支持独奏/合奏谱与简谱，导入 MusicXML、MIDI、PDF 与乐谱图片，内置本地 OMR 模型（Audiveris/copista/homr 等）做乐谱转录，音频转录为实验性功能；导出 PDF/PNG/SVG/MusicXML/MIDI/WAV。数据与曲库本地存储，支持局域网分享与触屏操作。安装包未签名，Intel Mac 部分转录模型不可用。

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

- 通过 MCP 一键连接已装 agent（Codex、Claude Code、Kimi Code 等多个）
- 本地乐谱转录模型：Audiveris、copista、homr（ONNX），可读图片与 PDF
- 音频转 MIDI/乐谱（实验性）：MuScriptor、Piano Transcription、DuET、Beat This!
- 导出 MusicXML/MIDI/PDF/PNG/SVG/WAV，支持循环练习与节拍器

## 适用场景

- 让 agent 帮我创建或编配乐谱并直接在谱面上检查修改
- 把 PDF/图片乐谱或音频转写成可编辑的谱子
- 导出 MusicXML 继续在制谱软件里编辑，或导 PDF 打印
- 练习时循环选中小节、调节速度并开节拍器

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L21: Ossia connects to popular AI agents with one click (see Connect an agent for the full list). It also lets you:
> L148: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21 --> 63
    line [24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51, 53, 57, 58, 59, 60, 60]
```

2026-12-04 24 → 2027-01-02 60（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8b0496d20366` · [字段定义](../../DATASET.md)*
