# lefinehq/nakkash

⭐ 122 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lefinehq/nakkash) · [官网](https://nakkash.lefine.ai) · 组织维护

**面向 AI agent 的可编程动效与视频渲染引擎**

以 JSON 场景文件描述视频，引擎负责逐帧计算、数值化检查与原生渲染，无需浏览器或运行时。为 agent 设计：单行修改、以数字返回校验结果，无需逐帧查看；支持 H.264/HEVC/ProRes/AV1 输出，可导入 .aep/.prproj/.fcpxml/.motn 项目及 .mogrt/.moti 模板。提供 macOS Apple Silicon 与 Linux x86_64 预编译二进制、crates.io 安装与 Colab 笔记本；Linux 需执行 nakkash codecs fetch 启用 H.264。原名 motion，2026-11-17 更名。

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

- 场景即数据：少量 JSON 行描述意图，引擎计算每一帧
- 面向 agent：单行编辑与以数字回答的自动检查
- 原生渲染：浮点合成、真实运动模糊、H.264/HEVC/ProRes/AV1 直接输出
- nakkash skill install 安装 agent 技能（场景、模板、渐变背景）

## 适用场景

- 用场景文件程序化生成动效短片与 9:16 竖版视频
- 让 agent 按简报生成模板变体
- 导入 After Effects/Premiere/FCP 项目转为可编辑场景

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, AI-native engine for programmable motion graphics and video.**
> L10: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `439510bd993e` · [字段定义](../../DATASET.md)*
