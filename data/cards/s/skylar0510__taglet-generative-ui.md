# skylar0510/taglet-generative-ui

⭐ 14 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/skylar0510/taglet-generative-ui) · 个人维护 · 中文 README

**给自建聊天前端用的 LLM 生成式 UI 组件包**

一套聊天交互 UI 插件包，让大模型在对话中按需输出 `<option>` 单选卡、`<action>` 胶囊/确认卡与 `<widget>` 沙盒 HTML 小组件三类交互块，供自建的 React/PWA 与 SwiftUI 聊天前端直接引入或 Fork 修改。附带 Python 与 JS 双端零依赖流式解析器、离线沙盒与桥接机制、可选 SQLite 跨端状态同步，以及可复制改写的系统提示词模板。面向自建 AI 聊天应用（私人助手、伴侣、工具型对话）且不想引入重型 Agent 框架的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层交互标签协议：<option>/<action>/<widget>，JSON 流式解析防闪烁
- widget 离线沙盒：禁外链、拦截跳转、window.Taglet 桥接与文本降级
- Python/JS 零依赖解析器 + React 组件 + SwiftPM 包（iOS 17+/macOS 14+）
- 附系统提示词模板与免构建本地 Playground 演示页

## 适用场景

- 给自己的 AI 聊天应用加选项卡与快捷追问按钮
- 在对话里展示可交互的教学可视化小组件
- Web 与 iOS/macOS 客户端之间同步组件状态

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: > 一套轻量、可自由魔改的聊天交互 UI 插件包：让大模型在普通对话里按需输出 `<option>`（单选卡）、`<action>`（追问胶囊 / 确认卡）和 `<widget>`（沙盒 HTML 小组件），可直接接入自建的 **R
> L13: 这个仓库把一套已经跑通的三层交互组件拆了出来，你可以**直接当依赖引入**，也可以**直接 Fork 走改成自己的视觉风格**：
> L56: JavaScript / TypeScript（纯前端即可解析，不强制依赖 Python 后端）：

## 星数曲线

```mermaid
xychart-beta
    title "skylar0510/taglet-generative-ui 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 15
    line [4, 13, 14, 14]
```

2026-12-21 4 → 2026-12-24 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e0cc424d3583` · [字段定义](../../DATASET.md)*
