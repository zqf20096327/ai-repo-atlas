# lefinehq/nakkash

⭐ 171 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 AI agent 的 JSON 场景文件驱动的动态图形/视频渲染引擎**

用 Rust 编写的可编程动态图形与视频引擎：场景以 JSON 数据描述，引擎据此逐帧计算并原生渲染，直接输出 H.264/HEVC/ProRes/AV1，无需浏览器。设计目标为 AI agent 工作流：单行修改场景即可重渲染，`nakkash check` 以逐行数字反馈问题与修复建议，agent 依此闭环迭代。可安装 agent skill（Claude Code 及读取 .agents/skills 的 agent），另提供 TypeScript SDK、`.aep`/`.fcpxml` 等项目文件的（部分）导入，以及 crates.io 安装、GitHub Releases 预编译二进制和 Colab 零安装体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 场景即 JSON 数据，改一行重渲染即得新视频
- nakkash check 逐条报告问题与修复建议，适配 agent 闭环
- 原生渲染：浮点合成、真实运动模糊，直接输出 H.264/HEVC/ProRes/AV1
- 支持导入 .aep/.prproj/.fcpxml/.motn/.drp 等项目文件（部分兼容并报告差异）

## 适用场景

- 让 agent 根据一段 brief 自动生成标题卡、竖版社媒短视频
- 批量生成同一模板的多个变体视频
- 从 After Effects 等工具的项目文件迁移部分场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L72: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L56: The agent writes the scene, `nakkash check` answers with one line per problem and its fix, and the agent applies it

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 187
    line [11, 14, 18, 19, 22, 23, 24, 25, 28, 40, 68, 97, 103, 122, 171]
```

2026-11-28 11 → 2026-12-27 171（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7537ce313706` · [字段定义](../../DATASET.md)*
