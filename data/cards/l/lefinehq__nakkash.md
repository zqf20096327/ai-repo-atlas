# lefinehq/nakkash

⭐ 40 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 agent 的可编程动态图形与视频渲染引擎**

以 JSON 场景文件描述视频内容，nakkash 负责校验、按行编辑并逐帧原生渲染，输出 H.264/HEVC/ProRes/AV1，无需浏览器或运行时。面向编写场景文件的 agent 与开发者：场景即数据，检查结果以数字回答，支持导入 .aep 工程与 .mogrt 模板（兼容性声明），提供 `nakkash skill install` 安装 agent 技能。提供 macOS Apple Silicon 与 Linux x86_64 预编译二进制、Colab 笔记本及源码构建（首次构建需编译整个 workspace）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景文件为 JSON 数据，渲染引擎逐帧生成视频
- 面向 agent 设计：单行编辑、数值化检查、agent 技能安装命令
- 原生渲染：浮点精度合成、真实运动模糊、多编码格式直接输出
- 支持导入 .aep 工程与 .mogrt 模板

## 适用场景

- 让 agent 通过编辑场景文件生成动态图形视频
- 程序化批量渲染短视频与竖版 reels
- 将已有的 .aep 工程或 .mogrt 模板转为场景文件再加工

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, AI-native engine for programmable motion graphics and video.**
> L10: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L58: - For agents: install the agent skills with `nakkash skill install` (scenes, templates, and gradient backgrounds), 

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5 --> 43
    line [8, 9, 11, 14, 18, 19, 22, 23, 24, 25, 28, 40]
```

2026-11-23 8 → 2026-12-22 40（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f424881dee9e` · [字段定义](../../DATASET.md)*
