# lefinehq/nakkash

⭐ 232 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 AI agent 的可编程动态图形与视频渲染引擎**

以 Rust 编写的视频/动态图形渲染引擎：场景以 JSON 数据描述，引擎逐帧计算并原生输出 H.264/HEVC/ProRes/AV1，无需浏览器。为 agent 工作流设计——一行改动即可重渲染、`nakkash check` 以数字逐条报告问题及修复。提供 Claude Code/Codex 等 agent 技能（标题、影片、数据图表、音效等 6 个 skill）、TypeScript SDK（Bun/Node 22+），并可部分导入 .aep/.prproj/.fcpxml/Lottie 等既有工程格式。面向使用 agent 生成视频的开发者与动效设计师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 场景即 JSON 数据，改一行重渲染出新视频
- check 机制以逐条数字报告问题与修复，供 agent 闭环迭代
- 原生渲染引擎输出 H.264/HEVC/ProRes/AV1，无需浏览器
- 支持导入 .aep/.prproj/.fcpxml/.mogrt/Lottie 等格式（部分兼容）

## 适用场景

- 让 agent 根据简报生成产品发布短片
- 从 JSON 模板批量生成标题卡、字幕条、竖版社交短视频
- 把小数据表转成图表影片
- 复用 After Effects 等工程的既有素材转成场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L79: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L40: nakkash skill install --to claude-project   # Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 253
    line [18, 19, 22, 23, 24, 25, 28, 40, 68, 97, 103, 122, 171, 191, 222, 225, 232]
```

2026-12-03 18 → 2027-01-01 232（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f0a5fee9cd60` · [字段定义](../../DATASET.md)*
