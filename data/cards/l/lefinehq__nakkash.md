# lefinehq/nakkash

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/lefinehq/nakkash) · 组织维护

**面向 agent 的可编程动态图形与视频渲染引擎**

以 JSON 场景文件描述视频内容，引擎负责校验、逐帧渲染并原生输出 H.264/HEVC/ProRes/AV1，不依赖浏览器。为 agent 工作流设计：支持单行编辑、以数字返回的检查结果、agent 技能安装（nakkash skill install）。可导入 .aep 工程与 .mogrt 模板作为场景（兼容性说明）。当前处于早期开发阶段，需从源码构建（Rust/cargo）。面向使用 LLM agent 生成视频的开发者与动效设计场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 场景即数据：少量行描述发生什么，引擎逐帧生成
- 原生渲染：浮点合成、真实运动模糊、H.264/HEVC/ProRes/AV1 输出
- .aep 工程与 .mogrt 模板可导入为场景
- 提供 agent 技能安装命令 nakkash skill install

## 适用场景

- 让 agent 从简短描述生成产品发布、品牌或数据故事类视频
- 以代码方式批量生成模板变体视频
- 在无浏览器环境中做可编程合成与动效渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source, AI-native engine for programmable motion graphics and video.**
> L10: - **Made for agents.** One-line edits, checks that answer in numbers, and no frames to look at.
> L41: - For agents: install the agent skills with `nakkash skill install` (scenes, templates, and gradient backgrounds), 

## 星数曲线

```mermaid
xychart-beta
    title "lefinehq/nakkash 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 7 --> 26
    line [8, 9, 11, 14, 18, 19, 22, 23, 24, 25, 25]
```

2026-11-21 8 → 2026-12-20 25（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `681826f17e69` · [字段定义](../../DATASET.md)*
