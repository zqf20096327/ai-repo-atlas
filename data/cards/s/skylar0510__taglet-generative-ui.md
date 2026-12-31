# skylar0510/taglet-generative-ui

⭐ 15 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/skylar0510/taglet-generative-ui) · 个人维护 · 中文 README

**为自建聊天前端提供 LLM 生成式 UI 组件的插件包**

一组可嵌入 React/PWA 与 SwiftUI 聊天前端的 UI 组件库：通过系统提示词让模型在回复中输出 <option>、<action>、<widget> 三类标签，由 Python 与 JS 零依赖解析器解析为结构化块并渲染为单选卡、确认卡与沙盒 HTML 小组件。处理流式防闪烁、CSP/frame-src 沙盒隔离、跨端状态同步（可选 SQLite 乐观锁）等细节，样式可通过 CSS 变量替换；MIT 协议，Playground 页面可本地静态打开。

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

- 三层标签协议：<option>/<action>/<widget>，Python 与 JS 双端零依赖解析器
- <widget> 沙盒隔离：CSP 禁止联网、frame-src 'none'、来源校验与纯文本降级
- React 组件与 SwiftUI（iOS 17+/macOS 14+）SwiftPM 包双端支持
- 可选 SQLite 乐观锁跨端状态同步与可替换主题样式

## 适用场景

- 给自己的 AI 聊天应用加选项卡与确认按钮
- 在对话里展示 AI 生成的交互式教学演示或小游戏
- Web 与 iOS/macOS 双端聊天客户端共用一套交互组件

## 场景标签

 · 领域:AI 应用开发/UI 组件库

## 证据(README 行号)

> L5: > 一套轻量、可自由魔改的聊天交互 UI 插件包：让大模型在普通对话里按需输出 `<option>`（单选卡）、`<action>`（追问胶囊 / 确认卡）和 `<widget>`（沙盒 HTML 小组件），可直接接入自建的 **R
> L13: 这个仓库把一套已经跑通的三层交互组件拆了出来，你可以**直接当依赖引入**，也可以**直接 Fork 走改成自己的视觉风格**：
> L63: ### 3. 接入 React / PWA

## 星数曲线

```mermaid
xychart-beta
    title "skylar0510/taglet-generative-ui 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 16
    line [4, 13, 14, 15, 15]
```

2026-12-21 4 → 2026-12-31 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5340ea81325` · [字段定义](../../DATASET.md)*
