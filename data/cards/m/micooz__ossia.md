# micooz/ossia

⭐ 48 · Rust · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/micooz/ossia) · [官网](http://ossia.apporz.com) · 个人维护 · 中文 README

**AI 原生乐谱软件：通过对话让 agent 创建、编排与转录乐谱**

基于 Rust 与 LilyPond 引擎的开源乐谱软件，用户通过 AI agent 对话完成制谱、编曲、转谱与乐理分析。软件内置 MCP 配置与 Skill，可一键检测并连接多个 agent 客户端；支持导入 MusicXML/MIDI/PDF/图片与音频转谱（可选本地或在线 OMR 模型服务），导出 PDF/PNG/SVG/MusicXML/MIDI/WAV。乐谱库、版本历史本地存储。安装包未签名，macOS 应用未经公证；多数图像与音频转谱模型不支持 Intel Mac。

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

- 一键连接多个 agent（MCP 配置与 Skill，支持手动接入其他 agent）
- 导入乐谱图片/PDF，可选本地 OMR（Audiveris、Copisteria、homr）或在线服务
- 音频转 MIDI 的模型服务（MuScriptor、Piano Transcription、DuET、Beat This!）
- 乐谱库与版本历史本地存储，更新源可切换国内优化线路

## 适用场景

- 和 agent 对话创建或改编独奏、合奏与吉他谱
- 把乐谱图片或 PDF 转成可编辑乐谱并校对
- 把录音或 MIDI 转成草稿乐谱并整理速度与版面
- 导出 MusicXML 在其他制谱软件中继续编辑

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L11: Ossia is AI-native music notation software built for a great experience. It gives AI agents the tools and guidance 
> L116: Ossia can detect and connect these agents directly:
> L126: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 51
    line [12, 15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48]
```

2026-11-26 12 → 2026-12-23 48（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4fe20af951e3` · [字段定义](../../DATASET.md)*
