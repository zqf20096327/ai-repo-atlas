# claw-works/muser

⭐ 43 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/claw-works/muser) · 组织维护 · 中文 README

**供 AI agent 编排音乐的无头编曲引擎**

以确定性音频引擎为核心，将项目 JSON 作为结构化项目格式，配套 CLI 与 MCP server，供 Claude Code、Cursor 等 agent 通过编写/编辑项目文件来表达音乐意图并渲染为音频。功能覆盖多轨编曲、100+ 内置合成乐器、SFZ 采样器、CLAP/VST3/LV2 第三方插件、效果链与混音路由、自动化，以及面向 agent 的 audition/mix-report/analyze 报告、MIDI/ABC/WAV 导出、语音库录制与歌声模型训练（实验性）。音频由 manguebyte Rust 框架实时合成，无需系统 MIDI 合成器。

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

- 结构化项目 JSON + CLI + MCP server，agent 写数据而非操作界面
- 100+ 内置合成乐器与 SFZ 采样器，支持 CLAP/VST3/LV2 第三方插件
- muser analyze/mix-report/audition 输出文本报告供 agent 无听觉调整混音
- WAV/MIDI/ABC 导出，支持录制个人语音库与训练歌声模型

## 适用场景

- 用自然语言让 AI agent 编写并渲染电子、lo-fi 或影视配乐曲目
- 通过描述听感让 agent 修改鼓组、结构并进行混音
- 导出 MIDI/ABC 在 DAW 或记谱工具中继续处理
- 录制自己的声音制成语音库供编曲演唱

## 场景标签

 · 领域:音乐创作/AI 工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `789791617d56` · [字段定义](../../DATASET.md)*
