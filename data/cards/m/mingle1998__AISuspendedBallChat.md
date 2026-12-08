# mingle1998/AISuspendedBallChat

⭐ 38 · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/mingle1998/AISuspendedBallChat) · [官网](https://www.npmjs.com/package/ai-suspended-ball-chat) · 个人维护 · 中文 README

**Vue3 悬浮球 AI 聊天组件：为业务接入 AI 对话界面**

面向 Vue3 项目的前端 AI 聊天组件库，提供悬浮球与独立面板两种形态。支持普通请求、SSE 流式与 WebSocket 三种请求模式，内置图片上传、语音输入与播报、本地历史记录管理、深度思考开关、上下文引用、工单搜集等配置项；后端接口可自定义（SSE 格式约定见文档），也可通过 openai-config 直连 OpenAI 兼容接口；对话流中可渲染自定义组件（shoelace）与 ECharts 图表。其他技术栈需使用 ai-chat-embed 版本。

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

- 悬浮球/独立面板两种形态的 Vue3 聊天组件
- 普通请求、SSE 流式、WebSocket 三种请求模式
- 自定义后端 SSE 数据格式与 OpenAI 兼容接口直连
- 对话流中渲染自定义组件（shoelace）与 ECharts 图表

## 适用场景

- 给已有 Vue3 业务系统添加悬浮球 AI 助手
- 构建 AI 简历助手、AI 编程助手等场景化聊天入口
- 对接自有后端流式接口快速搭出对话界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个功能强大的AI聊天Vue3组件，支持流式响应、图片上传、语音播报、历史记录管理等功能。该AI组件可以作为悬浮球或独立面板使用。
> L19: - 🤖 **AI对话**: 支持与AI进行自然语言对话
> L229: |`openai-config`|`OpenAIConfig \|null`|-|可选的 OpenAI 兼容接口直连配置|

## 星数曲线

```mermaid
xychart-beta
    title "mingle1998/AISuspendedBallChat 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-02", "2026-12-08"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-08 37 → 2026-12-08 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `517e2eb3b9fe` · [字段定义](../../DATASET.md)*
