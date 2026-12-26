# micooz/ossia

⭐ 58 · Rust · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 个人维护 · 中文 README

**面向音乐工作者的 AI 乐谱编辑器：经 MCP 由 agent 创建编配乐谱**

开源（GPL-3.0+）乐谱编辑器，提供 macOS（Apple Silicon/Intel）与 Windows x64 安装包。核心机制是通过 MCP 与本地 agent 连接，用户在对话中以 $ossia / /ossia 指令驱动乐谱创建、编配、转谱与导出；软件本体支持五线谱/简谱编辑、MusicXML/MIDI/PDF/图片导入、PDF/PNG/SVG/MusicXML/MIDI/WAV 导出、循环播放练习与批注。音频转谱与图像 OMR 依赖可选的本地或在线模型服务，多数图像/音频模型不支持 Intel Mac。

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

- 通过 MCP 一键检测并连接 10 种 agent，其他 agent 可按配置手动接入
- 支持从音频转录生成草稿乐谱，及 PDF/图片的 OMR 识别导入
- 导出 MusicXML、MIDI、PDF、PNG、SVG、WAV
- 乐谱库、导入原件与版本历史本地存储于 ~/.ossia

## 适用场景

- 让 agent 帮我创建或编配乐谱并导出 MusicXML
- 把录音转成草稿乐谱再逐段核对修改
- 导入 PDF/图片乐谱并让 agent 检查纠错
- 循环选段、调节速度配合节拍器练习演奏

## 场景标签

 · 领域:音乐/桌面工具

## 证据(README 行号)

> L11: Ossia is open-source AI music notation software. Create, arrange, and practice music with the AI agent you already 
> L25: - Turn any recording into a draft score with an audio transcription model enabled.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b55c4ea328cd` · [字段定义](../../DATASET.md)*
