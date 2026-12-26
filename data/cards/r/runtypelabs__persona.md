# runtypelabs/persona

⭐ 276 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/runtypelabs/persona) · [官网](https://persona-chat.dev) · 组织维护

**网站嵌入式 AI 聊天 widget：零框架依赖、WebMCP 原生**

TypeScript 编写的可主题化、可插拔聊天 widget，零框架依赖，以 Vanilla JS 渲染并控制初始包体积。支持 SSE 流式响应、clientToken 直接安装、WebMCP/页面工具、内置本地客户端工具、语音输入输出、多模态内容、工具调用可视化、审批门、artifact 渲染、安全的 markdown/HTML 渲染，以及覆盖 UI 各层的插件系统。后端无关，可接任意 SSE 后端；仓库另提供可选 Hono 代理包、35+ 演示页与多个框架适配示例。三种布局：Floating/Docked/Fullscreen。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零框架依赖，npm 包或 <script> 标签两种安装方式
- WebMCP/页面工具、工具调用可视化与审批门
- 语音输入输出（Web Speech API 或 Runtype WebSocket 服务，含 barge-in 与 VAD）
- SSE 流式渲染，插件系统覆盖 UI 各层

## 适用场景

- 在现有网站上以声明式配置嵌入 AI 助手
- 用 React/Vue 之外的纯 TS/JS hooks 构建 AI 前端体验
- 为文档、销售、客服页面添加浮动或停靠的 copilot

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A themeable, pluggable AI chat widget for websites: built in TypeScript with zero framework dependencies. It renders
> L64: Persona is designed to be backend-agnostic. You can plug it into any streaming agent or model SDK using the Persona

## 星数曲线

```mermaid
xychart-beta
    title "runtypelabs/persona 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-26"]
    y-axis "stars" 264 --> 277
    line [266, 265, 266, 267, 268, 270, 271, 274, 276, 276]
```

2026-11-27 266 → 2026-12-26 276（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `479573fda055` · [字段定义](../../DATASET.md)*
