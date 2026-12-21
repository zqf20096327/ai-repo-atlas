# micooz/ossia

⭐ 47 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/micooz/ossia) · [官网](http://ossia.apporz.com) · 组织维护 · 中文 README

**AI-native 乐谱软件：让 agent 通过对话创建与编辑乐谱**

面向音乐创作者、教师与制谱者的开源（GPL-3.0）乐谱软件，核心机制是通过 MCP/集成面板连接 AI agent（Codex、Claude Code、DeepSeek Harness 等），以 `$ossia`/`/ossia` 指令驱动对话式制谱、编曲、转谱与乐理分析。本地支持五线谱/简谱编写、MusicXML/MIDI/PDF/图片导入导出（PDF/PNG/SVG/WAV），乐谱库与版本历史存于本地目录。限制：安装包未签名，图像/音频转谱模型不支持 Intel Mac，音频转谱为实验性且结果需人工校对。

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

- 一键连接主流 agent（Codex/Claude Code/DeepSeek Harness 等），其他 agent 可经 MCP 配置手动接入
- MusicXML/MIDI/PDF/图片导入，PDF/PNG/SVG/MusicXML/MIDI/WAV 导出
- 本地或在线 OMR 乐谱识别，音频转谱模型链（MuScriptor/Piano Transcription/DuET/Beat This!）
- 乐谱库、原始文件与版本历史全部本地存储，支持局域网分享

## 适用场景

- 从一段录音或乐谱图片生成草稿乐谱并让 agent 校对细化
- 把现有曲目编配为四手联弹、吉他谱或简谱
- 分析调性与和声、移调，用于教学场景

## 场景标签

 · 领域:音乐/创作工具

## 证据(README 行号)

> L11: Ossia is AI-native music notation software built for a great experience. It gives AI agents the tools and guidance 
> L21: Ossia connects to popular AI agents with one click (see Connect an agent for the full list). It also lets you:
> L116: Ossia can detect and connect these agents directly:

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 50
    line [12, 15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47]
```

2026-11-26 12 → 2026-12-21 47（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `751b6b99dc20` · [字段定义](../../DATASET.md)*
