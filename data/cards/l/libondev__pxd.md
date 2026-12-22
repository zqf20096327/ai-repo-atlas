# libondev/pxd

⭐ 20 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/libondev/pxd) · [官网](https://pxd.libondev.cn/) · 个人维护 · 中文 README

**Vue 3 组件库，附带 AI agent 驱动 UI 的桥接层**

面向 Vue 3.3+ 的通用 UI 组件库，内置明暗主题（CSS 变量切换）、PC/移动端适配、可关闭动画的无障碍模式、焦点陷阱与 ARIA 支持，ESM-only 支持完整 tree-shaking，类型定义齐全。特色是 agent bridge：通过 `pxd/agent` 的 snapshot/act/query 让 AI agent 读取页面并调用组件动作，含 WebMCP 注册、逐步 allow 策略门控、密钥字段脱敏与可观测性；组件需主动接入，未导入时不产生开销。文档以 Markdown 形式随包发布，可在 node_modules 离线阅读。README 标明项目处于活跃开发中，尚未可用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent bridge：snapshot/act/query 让 AI agent 读取并驱动组件动作，支持 WebMCP 注册
- 逐步策略门控（args 与 abort signal）、密钥脱敏、禁用控件拒绝调用
- 明暗主题为纯 CSS 变量，单个 class 切换；可完全关闭动画
- 聊天 UI 组件：Bubble、Reasoning、ToolCall、Mention、Command

## 适用场景

- 为 Vue 3 项目搭建支持明暗主题与移动端适配的设计系统
- 让 AI agent 通过结构化快照而非截图/DOM 转储操作应用 UI
- 构建带推理与工具调用展示的聊天界面

## 场景标签

 · 领域:前端/组件库

## 证据(README 行号)

> L3: A universal UI component library for Vue 3.3+. Built-in light/dark theme, PC & mobile ready, animation-free mode sup
> L20: - 🤖 **Agent-ready**: `pxd/agent` exposes components to AI agents through `snapshot` / `act` / `query`, with WebMCP 
> L32: Your components can drive themselves. With one call, an AI agent reads the page and calls component actions directl

## 星数曲线

```mermaid
xychart-beta
    title "libondev/pxd 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2d7611d06496` · [字段定义](../../DATASET.md)*
