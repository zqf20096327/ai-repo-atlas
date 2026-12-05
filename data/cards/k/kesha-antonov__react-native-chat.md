# kesha-antonov/react-native-chat

⭐ 100 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**React Native/Web 聊天 UI 组件库，支持流式 AI 消息展示**

面向 React Native 与 react-native-web 开发者的聊天界面组件库，提供会话列表、表情回应、滑动回复、语音/视频笔记、位置消息、图片查看器等消息 UI 功能，其中包含逐 token 流式 AI 消息的展示与停止控件。保留 react-native-gifted-chat 的 IMessage 模型与 prop 名，提供 codemod 迁移命令；媒体录制与附件功能依赖可选的 peer 依赖包，安装后才启用。TypeScript 编写，兼容 Expo。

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

- 流式 AI 消息逐 token 渲染，带输入光标与停止控件
- 保留 react-native-gifted-chat 的 IMessage 模型与 props，提供 codemod 迁移
- 内置 emoji 键盘、附件菜单、语音/圆形视频笔记录制
- Expo 与 react-native-web 支持，主题 token 系统运行时切换

## 适用场景

- 在 React Native 应用中搭建聊天界面
- 构建需要展示 LLM 流式回复的 AI 对话界面
- 从 react-native-gifted-chat 迁移现有聊天代码

## 场景标签

 · 领域:移动/Web 开发/组件库

## 证据(README 行号)

> L14:  Chat list, photo viewer, reactions, swipe-to-reply, emoji keyboard, photo attachments, a voice note, a streamed AI
> L56: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control
> L82: - 📱 **Expo** & 🌐 **Web** - works with Expo and react-native-web

## 星数曲线

```mermaid
xychart-beta
    title "kesha-antonov/react-native-chat 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 71 --> 102
    line [74, 73, 79, 85, 87, 88, 89, 90, 93, 95, 96, 97, 98, 99, 100, 100]
```

2026-11-02 74 → 2026-12-05 100（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3a86fe20c0b0` · [字段定义](../../DATASET.md)*
