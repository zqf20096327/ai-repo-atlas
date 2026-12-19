# ultralytics/llm

⭐ 131 · JavaScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ultralytics/llm) · [官网](https://chatjs-ultralytics.vercel.app/examples/web/demo) · 组织维护

**给 Web 应用嵌入零依赖 AI 聊天挂件（SSE 流式+搜索）**

Ultralytics 出品的 JavaScript 聊天挂件，以 chat.min.js 单文件经 jsDelivr CDN 引入，零依赖、无框架（约 1700 行原生 JS）。前端负责对话 UI：SSE 流式输出、内置文档搜索模式、会话 ID 保持、页面上下文（可选 DOM 抓取，默认仅 meta description）、暗色模式、移动端适配与 WCAG 无障碍。需自备实现 POST /api/chat SSE 端点的后端；Python 后端脚手架尚未开放。当前为实验性开发阶段，建议生产用 @latest 或固定版本标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单文件 CDN 引入，零依赖原生 JavaScript，无需构建步骤
- SSE 流式输出、搜索模式、会话管理与页面上下文注入
- iOS/Android 全屏布局、安全区、键盘与返回键适配
- XSS 防护、WCAG 无障碍、主题可定制

## 适用场景

- 给网站加一个可定制的 AI 客服/助手聊天窗
- 文档站点接入基于当前页面上下文的问答
- 移动端 Web 应用嵌入流式对话界面

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: **Ultralytics LLM** provides a lightweight, production-ready JavaScript chat client for integrating AI-powered conve
> L71: - **⚡ Streaming**: Real-time SSE response streaming with abort support
> L86:   apiUrl: "/api/chat", // Chat endpoint that streams SSE

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/llm 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-19"]
    y-axis "stars" 123 --> 132
    line [124, 125, 128, 129, 131, 131]
```

2026-11-20 124 → 2026-12-19 131（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e821bc98be3` · [字段定义](../../DATASET.md)*
