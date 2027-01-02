# lefinehq/nakkash

⭐ 236 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**让 AI agent 用 JSON 场景文件生成动态图形与视频**

用 Rust 编写的可编程动态图形与视频渲染引擎：场景以 JSON 数据描述，引擎逐帧计算并原生渲染输出 H.264/HEVC/ProRes/AV1，无需浏览器或时间线。面向 AI agent 设计：单行修改场景、`nakkash check` 以数字形式反馈错误、接触表供 agent 查看，并提供可安装到 Claude Code / Codex 等环境的技能包（含 nakkash-film、nakkash-shots 等）。支持导入 .aep、.fcpxml、Lottie 等既有工程（部分兼容并报告遗漏项），另提供 TypeScript SDK。安装途径包括 cargo、预编译二进制、源码构建与 Colab。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景即 JSON 数据，改一行即可重新渲染出新视频
- 原生渲染：浮点合成、真实运动模糊，直接输出 H.264/HEVC/ProRes/AV1
- 提供 agent 技能包与 `nakkash check` 数字化校验回路
- 可导入 .aep/.fcpxml/Lottie 等多种既有工程格式（部分兼容）

## 适用场景

- 让 coding agent 根据简报生成产品发布视频
- 批量填充模板生成多版本标题卡、字幕条或竖屏社媒短片
- 把小数据表转成图表影片（nakkash-data 技能）
- 将 After Effects 等工具的既有工程转为可编程场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L79: - **Made for agents.** One-line edits, checks that answer in numbers, and one sheet to look at.
> L134: The `nakkash` source code is dual-licensed under Apache-2.0 or MIT, at your option. See LICENSE-APACHE and LICENSE

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 253
    line [18, 19, 22, 23, 24, 25, 28, 40, 68, 97, 103, 122, 171, 191, 222, 225, 232, 232]
```

2026-12-04 18 → 2027-01-02 232（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4311863735b4` · [字段定义](../../DATASET.md)*
