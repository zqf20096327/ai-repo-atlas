# lefinehq/nakkash

⭐ 191 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 AI agent 的 JSON 场景驱动动态图形与视频渲染引擎**

用 Rust 编写的可编程动态图形/视频引擎：场景以 JSON 数据描述，一行改动即可重新渲染出新视频，`nakkash check` 以逐条数值化报告反馈问题与修复建议，原生渲染直接输出 H.264/HEVC/ProRes/AV1。为 agent 工作流设计，提供可安装到 Claude Code、Codex 等环境的技能包及 film/launch/shots/data/sound 等多个技能；支持从 .aep/.prproj/.fcpxml 等项目格式部分导入。通过 crates.io、预编译二进制或源码构建安装，需 Rust 1.92+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景即数据：JSON 描述动效，引擎逐帧计算并原生渲染
- 面向 agent 的闭环：一行编辑+数值化检查反馈，agent 可自动修复
- 支持 .aep/.prproj/.fcpxml/.motn/.drp 等项目格式的部分导入
- 提供 TypeScript SDK（@nakkash/sdk，Bun/Node 22+）与多个可安装技能包

## 适用场景

- 让 Claude Code 等 agent 按简报生成标题卡、启动视频等短片
- 批量填充模板生成同一版式的多个视频变体
- 把小数据表转成图表影片
- 在 Colab 中零安装试用并跑基准测试

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L79: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L63: The agent writes the scene, `nakkash check` answers with one line per problem and its fix, and the agent applies it

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1 --> 208
    line [18, 19, 22, 23, 24, 25, 28, 40, 68, 97, 103, 122, 171, 191, 191]
```

2026-11-30 18 → 2026-12-29 191（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0a4b6a85c433` · [字段定义](../../DATASET.md)*
