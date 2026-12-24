# micooz/ossia

⭐ 51 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/micooz/ossia) · [官网](https://ossia.apporz.com) · 组织维护 · 中文 README

**面向 AI agent 的乐谱创作记谱软件，对话式制谱**

基于 Rust 与 LilyPond 引擎的开源记谱软件，通过 MCP 与 Skill 让用户在对话中创建、编配、转录与编辑乐谱。支持独奏/合奏谱、简谱、吉他指弹谱，可导入 MusicXML、MIDI、PDF 与乐谱图片（含本地或在线 OMR），将录音转为草稿乐谱，导出 PDF/PNG/SVG/MusicXML/MIDI/WAV。提供 macOS 与 Windows 安装包，乐谱库与版本历史存储在本地。README 提示转录结果需人工核对，安装包未签名。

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

- 一键连接多个 AI agent，其他 agent 可通过 MCP 配置手动接入
- 导入 PDF/图片支持本地 OMR（Audiveris、copista、homr）或在线服务
- 音频转录为乐谱（实验性），支持多乐器转 MIDI 与节拍检测模型
- 乐谱库、原始文件与版本历史本地存储，支持局域网共享

## 适用场景

- 和 agent 对话创作或编配乐谱，用于教学或专业制谱
- 把乐谱图片或 PDF 转成可编辑乐谱并校对修正
- 把录音或 MIDI 转成草稿乐谱再细化节奏与排版
- 把五线谱转换为简谱或吉他指弹谱

## 场景标签

 · 领域:音乐/创作工具

## 证据(README 行号)

> L11: Ossia is AI-native music notation software built for a great experience. It gives AI agents the tools and guidance 
> L126: Other agents can also connect manually using the MCP configuration and Skill provided in the connection guide, acc

## 星数曲线

```mermaid
xychart-beta
    title "micooz/ossia 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 54
    line [12, 15, 16, 19, 21, 23, 24, 26, 29, 30, 32, 33, 34, 36, 38, 40, 42, 44, 45, 47, 48, 51]
```

2026-11-26 12 → 2026-12-24 51（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `36b698203af4` · [字段定义](../../DATASET.md)*
