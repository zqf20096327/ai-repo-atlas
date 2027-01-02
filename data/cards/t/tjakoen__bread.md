# tjakoen/bread

⭐ 176 · Shell · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/tjakoen/bread) · [官网](https://tjakoen.github.io/bread/) · 个人维护

**面向人机共操作的无构建 AI 原生 Web 技术栈**

BREAD 是一个五层 Web 技术栈的伞形仓库与控制平面：batch（Bun+htmx 服务端渲染基底）、grain（AI 交互设计系统）、mill（Markdown CMS）、proof（AI 计划看板）、crumb（引导导览），由 PANTRY 应用组合。核心机制是把人类点击与 AI 决策统一为同一 Intent，经 SSE 推送渲染操作，AI 通过与人相同的通道操作 UI。本仓库本身不含代码，提供层级地图、cockpit/doctor/deps 等全栈运维命令，各层源码在 batch 与 grain 两个独立仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人类点击与 AI 决策统一为同一 Intent，经同一通道与 SSE 渲染操作流转
- 无构建步骤的服务端超媒体栈：Bun · TypeScript · CSS · htmx
- grain-mcp 提供 MCP 服务器（workspace 内使用）
- cockpit/doctor/deps 命令对整个栈做计划板、决策收件箱与版本漂移检查

## 适用场景

- 搭建无需打包器的服务端渲染 Web 项目
- 让编码代理在空仓库上按栈指引引导生成新项目
- 以看板与决策收件箱方式运维多仓库技术栈

## 场景标签

 · 领域:Web 开发框架

## 证据(README 行号)

> L5: A **no-build, AI-native web stack**, where every surface is addressable and operable by both a
> L26: The defining idea: a human click and an AI decision become the **same `Intent`**, flow through
> L30: This repo is a **map, not a monorepo**, and the stack's **control plane**: it links to where each

## 星数曲线

```mermaid
xychart-beta
    title "tjakoen/bread 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 175 --> 178
    line [177, 176, 176]
```

2026-12-04 177 → 2027-01-02 176（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `154a29fef687` · [字段定义](../../DATASET.md)*
