# kesha-antonov/react-native-chat

⭐ 106 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**React Native 与 Web 的聊天 UI 组件库，支持流式 AI 消息**

以 npm 包形式发布的 React Native/Web 聊天界面组件库，与 react-native-gifted-chat 的 IMessage 模型和 props 兼容，并提供 codemod 迁移命令。功能覆盖聊天列表、表情反应、滑动回复、附件菜单、语音/圆形视频录制、图片查看器、位置消息、深浅主题系统等；其中 AI 相关能力为 token 逐字流式输出的 AI 消息渲染（含打字光标与停止控制），需接入自有后端与模型。多媒体功能依赖可选 peer 依赖安装后自动启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 AI 消息渲染：token 逐字显示、打字光标与停止控制
- 与 react-native-gifted-chat 同构的 IMessage 模型，附 codemod 迁移
- 内置表情键盘、附件菜单、语音/圆形视频录制与内联播放
- 深浅主题 token 系统，运行时可切换，组件可整体覆写

## 适用场景

- 在 Expo 或 React Native 应用中搭建聊天界面
- 为 AI 助手对话界面渲染流式回复
- 从 react-native-gifted-chat 迁移并获得新增功能
- 构建支持语音、视频、位置等多媒体消息的聊天应用

## 场景标签

 · 领域:移动/Web 前端组件库

## 证据(README 行号)

> L12:  The most complete chat UI for React Native &amp; Web
> L56: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control
> L103: Kept in sync with upstream `react-native-gifted-chat`'s latest `master`, so you **keep everything it already has**

## 星数曲线

```mermaid
xychart-beta
    title "kesha-antonov/react-native-chat 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 86 --> 107
    line [87, 88, 89, 90, 93, 95, 96, 97, 98, 99, 100, 101, 103, 104, 106, 106]
```

2026-11-15 87 → 2026-12-14 106（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cb1cee904223` · [字段定义](../../DATASET.md)*
