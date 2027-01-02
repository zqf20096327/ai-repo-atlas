# lefinehq/nakkash

⭐ 232 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 AI agent 的 JSON 驱动动态图形与视频渲染引擎**

用 Rust 编写的可编程动态图形/视频引擎：场景以 JSON 数据描述，逐帧计算并原生渲染，输出 H.264/HEVC/ProRes/AV1，无需浏览器或时间线。为 agent 工作流设计：单行改动、check 命令逐项返回错误、contact sheet 供 agent 查看；提供面向 Claude Code 及读取 .agents/skills 的 agent 的技能安装命令，以及 TypeScript SDK 支持参数化场景。安装途径含 crates.io、GitHub Releases 预编译二进制、源码构建与 Colab 笔记本；从 AE/PR/FCP 等项目文件的导入为部分兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 场景文件一行改动即可重新渲染生成视频
- nakkash check 逐项返回错误、contact sheet 提供帧预览，形成 agent 迭代回路
- 原生渲染支持 H.264/HEVC/ProRes/AV1 输出与浮点合成、真实运动模糊
- 可导入 .aep/.prproj/.fcpxml/.motn/.drp/.mogrt/Lottie 等文件（部分兼容并报告遗漏项）

## 适用场景

- 让编码 agent 根据简报生成产品发布视频或标题卡
- 同一 JSON 模板批量产出多个版本的视频
- 9:16 竖版社交媒体短视频的自动化生成
- 把小型数据表转为图表视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L35: ## Use it with your agent
> L79: - **Made for agents.** One-line edits, checks that answer in numbers, and one sheet to look at.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6557d70088b8` · [字段定义](../../DATASET.md)*
