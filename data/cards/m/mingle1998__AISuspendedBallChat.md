# mingle1998/AISuspendedBallChat

⭐ 38 · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mingle1998/AISuspendedBallChat) · [官网](https://www.npmjs.com/package/ai-suspended-ball-chat) · 个人维护 · 中文 README

**Vue3 AI 聊天前端组件：悬浮球/面板形式的对话助手 UI**

面向 Vue3 项目发布的 AI 聊天组件库，提供悬浮球（SuspendedBallChat）与固定面板（ChatPanel/SessionChatPanel）两种形态。通过自定义后端接口或 OpenAI 兼容接口配置对接模型服务，支持普通请求、SSE 流式与 WebSocket 三种请求模式；内置图片上传与粘贴、语音输入与语音播报、本地历史存储、多会话管理（默认关闭，上限 30 条）、深度思考开关、ECharts 图表渲染与自定义插槽等能力。npm 分发，需业务方自行提供后端接口。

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

- 支持普通请求、SSE 流式、WebSocket 三种请求模式
- 图片上传/粘贴、语音输入、语音播报、历史记录与多会话管理
- 支持自定义后端接口及 OpenAI 兼容接口直连配置（openai-config）
- 提供丰富的 Props 配置、回调、事件与实例方法（sendMessage/stopRequest 等）

## 适用场景

- 在 Vue3 业务系统中嵌入悬浮球形式的 AI 对话助手
- 为 AI 简历助手、AI 编程助手等场景接入聊天面板
- 需要流式输出、图片上传与历史会话管理的前端聊天界面

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个功能强大的AI聊天Vue3组件，支持流式响应、图片上传、语音播报、历史记录管理等功能。该AI组件可以作为悬浮球或独立面板使用。
> L20: - 📡 **多模式请求**: 支持普通请求和流式(SSE)响应、WebSocket三种模式
> L289: |`openai-config`|`OpenAIConfig \|null`|-|可选的 OpenAI 兼容接口直连配置|

## 星数曲线

```mermaid
xychart-beta
    title "mingle1998/AISuspendedBallChat 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-21"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-22 37 → 2026-12-21 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ede7c2caaeae` · [字段定义](../../DATASET.md)*
