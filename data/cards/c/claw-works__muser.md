# claw-works/muser

⭐ 32 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/claw-works/muser) · 组织维护 · 中文 README

**面向 AI agent 的无界面音乐编曲引擎，JSON 进音频出**

无图形编辑器的 headless 编曲引擎：以结构化项目 JSON + CLI + MCP server 为接口，AI agent 通过写/改 JSON 表达编曲意图，引擎确定性地渲染成音频。内建 100+ 合成乐器、SFZ 采样器、效果链与总线混音、自动化、humanize、按小节编曲层，支持 CLAP/VST3/LV2 第三方插件。提供 audition/mix-report/analyze 等让无听觉能力的 agent 获取文本反馈的命令，可导出 WAV/MIDI/ABC，支持本地声卡播放与实时 live 演奏，也带给人工使用的网页混音/歌词/录音页面。安装为 GitHub 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化项目 JSON + CLI + MCP server 三种 AI 接口（L88）
- audition/mix-report/analyze 为 agent 输出文本化听觉报告
- 100+ 内建实时合成乐器，无需系统 MIDI 合成器
- 支持 SFZ 采样器与 CLAP/VST3/LV2 第三方插件

## 适用场景

- 让 Claude Code/Cursor 等 agent 用自然语言写并渲染一首曲子
- 对话式迭代编曲并导出 WAV/MIDI 到 DAW
- 录制自己的普通话音库让歌声唱歌词
- 远程 SSH 场景下通过浏览器播放并调音

## 场景标签

 · 领域:音频/音乐制作

## 证据(README 行号)

> L7: **A headless music-arrangement engine built for AI.**
> L10: **a structured project format + a CLI + an MCP server**: an AI agent expresses musical intent by writing or editing
> L13: Design principle: **the engine owns the deterministic "audio truth", the AI owns "intent translation", and the inte

## 星数曲线

```mermaid
xychart-beta
    title "claw-works/muser 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 6 --> 34
    line [8, 9, 10, 14, 15, 18, 19, 20, 21, 22, 24, 25, 26, 27, 29, 30, 32, 32]
```

2026-11-08 8 → 2026-12-08 32（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4ae31f26ac46` · [字段定义](../../DATASET.md)*
