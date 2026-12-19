# claw-works/muser

⭐ 43 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/claw-works/muser) · 组织维护 · 中文 README

**为 AI agent 设计的无头音乐编排引擎**

把音频编排做成数据驱动的工程：agent 通过编写/编辑项目 JSON 表达音乐意图，CLI 或 MCP server 将其确定性地渲染为音频，不需要鼠标操作编辑器。支持多轨编排、100+ 内置合成乐器、SFZ 采样器、CLAP/VST3/LV2 插件、效果链与总线混音、自动化曲线，并提供 audition/mix-report/analyze 等面向 agent 的文字反馈接口，支持导出 WAV/MIDI/ABC，附 live 演奏、歌词编辑、自录音色库与歌声训练（实验性）等页面。安装通过 GitHub 安装脚本，官方提供 SKILLS.md 指导 agent 使用。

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

- 结构化项目 JSON + CLI + MCP server 三层接口，引擎确定性渲染音频
- 面向 agent 的文字化感知接口：muser audition、mix-report、analyze 生成可读报告
- 100+ 内置实时合成乐器、SFZ 采样器与 CLAP/VST3/LV2 第三方插件支持
- 导出标准 MIDI/ABC/WAV，可对接 DAW 与记谱工具

## 适用场景

- 用自然语言让 AI agent 作曲、编曲并渲染成曲
- 对话式迭代混音：描述听感让 agent 修改工程
- 远程通过 SSH 用 muser view 播放并实时调整混音
- 录制自己的语音音色库或训练个人歌声模型（实验性）

## 场景标签

 · 领域:音乐创作/音频工程

## 证据(README 行号)

> L7: **A headless music-arrangement engine built for AI.**
> L10: **a structured project format + a CLI + an MCP server**: an AI agent expresses musical intent by writing or editing
> L89: - Two AI interfaces: **CLI** (shell calls) and **MCP server** (direct tool calls from the agent)

## 星数曲线

```mermaid
xychart-beta
    title "claw-works/muser 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 45
    line [21, 22, 24, 25, 26, 27, 29, 30, 32, 33, 35, 36, 37, 38, 41, 43, 43]
```

2026-11-20 21 → 2026-12-19 43（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dd3290d6235e` · [字段定义](../../DATASET.md)*
