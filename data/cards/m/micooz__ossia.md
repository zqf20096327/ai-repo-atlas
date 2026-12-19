# micooz/ossia

⭐ 44 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/micooz/ossia) · [官网](http://ossia.apporz.com) · 组织维护 · 中文 README

**AI 原生乐谱软件：让 agent 通过对话创建、编排乐谱**

面向音乐创作者与教育者的桌面乐谱软件，通过为 AI agent 提供工具与指引，使用户以对话方式创建、导入、编排名类乐谱（含简谱、吉他谱）。支持导入 MusicXML/MIDI/PDF/图片，可选本地或在线 OMR 识别，音频转录为初稿乐谱；导出 PDF/PNG/SVG/MusicXML/MIDI/WAV。通过 MCP 配置与 Skill 接入 agent，模型服务（OMR、音频转录）均为可选，部分权重限非商用。安装包未签名，macOS 非 Apple Silicon 机型不支持部分图像/音频转录模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键检测并连接多个 agent，其他 agent 可经 MCP 配置与 Skill 手动接入
- 导入图片/PDF 可选本地或在线 OMR 识别转录
- 音频转录为乐谱（实验性），支持多乐器/钢琴 MIDI 各阶段模型
- 乐谱库、版本历史与数据本地存储，支持局域网分享与触屏浏览

## 适用场景

- 从乐谱图片/PDF 导入并让 agent 校对纠错
- 让 agent 把现有作品改编为钢琴四手联弹或吉他谱
- 通过对话创作旋律、和声与伴奏并调整布局
- 分析调性与和声并转调

## 场景标签

 · 领域:音乐/创作工具

## 证据(README 行号)

> L11: Ossia is AI-native music notation software built for a great experience. It gives AI agents the tools and guidance 
> L21: Ossia connects to popular AI agents with one click (see Connect an agent for the full list). It also lets you:
> L114: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 47
    line [12, 15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44]
```

2026-11-26 12 → 2026-12-19 44（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6469620fbd45` · [字段定义](../../DATASET.md)*
