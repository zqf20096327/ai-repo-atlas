# muser-audio/muser

⭐ 45 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/muser-audio/muser) · 个人维护 · 中文 README

**面向 AI agent 的无界面编曲引擎：写 JSON 即出音频**

将确定性音频引擎封装在结构化项目格式、CLI 与 MCP server 之后：AI agent 通过编写/编辑项目 JSON 表达编曲意图，引擎将其渲染为音频，二者以接口层为契约。内置 100+ 合成乐器、SFZ 采样器、CLAP/VST3/LV2 插件加载、混音路由与自动化，并为 agent 提供 audition/mix-report/analyze 等无听觉反馈命令。用户无需编程，通过可执行命令的 agent（Claude Code、Cursor 等）以自然语言创建、修改并导出 WAV/MIDI/ABC。自带个人声库录制与歌手模型训练（实验性）。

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

- 结构化项目 JSON + CLI + MCP server 的 agent 编曲接口
- 100+ 实时合成内置乐器与 SFZ 采样器，无系统 MIDI 依赖
- muser audition/mix-report/analyze 为无听觉的 agent 提供参数与混音反馈
- 支持 CLAP/VST3/LV2 第三方插件、MIDI/ABC 导出与离线渲染

## 适用场景

- 让 Claude Code/Cursor 等 agent 按自然语言描述生成并修改乐曲
- 用项目 JSON 与 ABC/grid 简记批量编排多轨编曲
- 录制自己的声音库并训练个人歌手模型来演唱歌词
- 导出 MIDI/ABC 到 DAW 或记谱工具继续制作

## 场景标签

 · 领域:音乐/音频创作工具

## 证据(README 行号)

> L7: **A headless music-arrangement engine built for AI.**
> L10: **a structured project format + a CLI + an MCP server**: an AI agent expresses musical intent by writing or editing
> L13: Design principle: **the engine owns the deterministic "audio truth", the AI owns "intent translation", and the inte

## 星数曲线

```mermaid
xychart-beta
    title "muser-audio/muser 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-12-25 44 → 2027-01-02 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6509332a96e2` · [字段定义](../../DATASET.md)*
