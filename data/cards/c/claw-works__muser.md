# claw-works/muser

⭐ 43 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/claw-works/muser) · 组织维护 · 中文 README

**为 AI agent 打造的无界面音乐编排引擎（JSON+CLI+MCP）**

无界面（headless）的音乐编排引擎：以结构化项目 JSON 为工程格式，配 CLI 与 MCP server，AI agent 通过编写或编辑 JSON 表达音乐意图，确定性音频引擎将其渲染为音频。支持多轨编排、100+ 内置合成乐器、SFZ 采样器、CLAP/VST3/LV2 第三方插件、混音路由与自动化，提供 muser analyze 听感报告、mix-report、sounds describe 等让 agent 无需听觉即可选音与混音的工具；支持导出 WAV/MIDI/ABC，含歌词编辑、自录声库与实验性歌声模型训练。面向使用 Claude Code、Cursor 等 agent 的普通用户与音乐创作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化项目 JSON + CLI + MCP server 的 agent 接口层
- 100+ 内置实时合成乐器与 SFZ 采样器，支持 CLAP/VST3/LV2 插件
- muser analyze / mix-report / sounds describe：为无听觉的 agent 提供文字化听感与混音数据
- 导出 WAV/MIDI/ABC，支持自录声库与实验性个人歌声模型

## 适用场景

- 用自然语言让 AI agent 帮我写一段电子乐或 lo-fi 钢琴曲并渲染出来
- 通过对话逐步调整编曲：加 breakdown、调音量、导出 MIDI 到 DAW
- 录下自己的声音做成声库，让项目用我的音色演唱
- 用 muser view 页面自己动手混音，或开 live 会话边听边改

## 场景标签

 · 领域:音乐创作/音频工具

## 证据(README 行号)

> L7: **A headless music-arrangement engine built for AI.**
> L10: **a structured project format + a CLI + an MCP server**: an AI agent expresses musical intent by writing or editing
> L13: Design principle: **the engine owns the deterministic "audio truth", the AI owns "intent translation", and the inte

## 星数曲线

```mermaid
xychart-beta
    title "claw-works/muser 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 20 --> 45
    line [22, 24, 25, 26, 27, 29, 30, 32, 33, 35, 36, 37, 38, 41, 43, 43]
```

2026-11-22 22 → 2026-12-21 43（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1885014fdbf8` · [字段定义](../../DATASET.md)*
