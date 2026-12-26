# lefinehq/nakkash

⭐ 122 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**为 AI agent 设计的 JSON 驱动动态图形/视频渲染引擎**

用 Rust 编写的可编程动态图形与视频引擎：场景以 JSON 数据描述，逐帧计算后原生渲染输出 H.264/HEVC/ProRes/AV1，无需浏览器或时间线。面向 AI agent 的工作流：agent 写场景，`nakkash check` 以每行一条的方式报告问题与修复。支持导入 .aep/.prproj/.fcpxml 等工程文件（部分兼容），提供 crates.io 安装、预编译二进制、Colab 零安装演示，以及面向 Bun/Node 的 TypeScript SDK。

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

- 场景文件即 JSON，改一行重新渲染出新视频
- 面向 agent 的检查机制：每个问题一行、附带修复建议
- 原生渲染：浮点合成、真实运动模糊、多编码器直出
- 支持导入 .aep/.prproj/.fcpxml/.motn/.drp 等工程与模板

## 适用场景

- 让 Claude Code/Codex 类 agent 按描述生成片头、字幕条等视频
- 用一个模板批量生成多个版本的产品宣传短片
- 从 After Effects 等工程文件迁移场景做程序化重渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Motion graphics from a JSON file. Built for AI agents, open source, written in Rust.**
> L63: - **Scenes are data.** A few lines say what should happen; nakkash works out every frame.

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 133
    line [9, 11, 14, 18, 19, 22, 23, 24, 25, 28, 40, 68, 97, 103, 122]
```

2026-11-27 9 → 2026-12-26 122（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6c376ce62d53` · [字段定义](../../DATASET.md)*
