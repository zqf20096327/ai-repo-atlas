# kesha-antonov/react-native-chat

⭐ 113 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**给 React Native/Web 开发者的聊天 UI 组件库，支持流式 AI 消息**

面向 React Native 与 Web 的聊天界面组件库，提供聊天列表、消息回复、表情回应、滑动归档、语音/视频消息、图片查看、链接预览、深色主题与 i18n 等功能；AI 相关能力为 token 级流式消息渲染（含打字光标与停止控制）。支持 TypeScript 泛型消息类型，可接入开发者自有后端，兼容 Expo 与 react-native-web。从 react-native-gifted-chat 迁移而来，接口兼容其 IMessage 结构，提供迁移指南与 codemod 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 级流式 AI 消息渲染，带打字光标与停止控制
- 兼容 react-native-gifted-chat 的 IMessage 接口，提供迁移指南与 codemod
- 聊天列表支持搜索、置顶、归档与拖拽，可接入自有后端
- 完整的 TypeScript 定义、主题系统与组件级自定义

## 适用场景

- 在 React Native 或 Expo 应用里搭建带 AI 助手的聊天界面
- 从 react-native-gifted-chat 迁移升级聊天组件
- 需要支持语音、视频、图片与文件消息的即时通讯 UI

## 场景标签

 · 领域:移动/Web 开发组件库

## 证据(README 行号)

> L12:  The most complete chat UI for React Native &amp; Web
> L62: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control
> L74: - 📱 **Expo** & 🌐 **Web** - works with Expo and react-native-web

## 星数曲线

```mermaid
xychart-beta
    title "kesha-antonov/react-native-chat 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 97 --> 114
    line [98, 99, 100, 101, 103, 104, 106, 107, 108, 109, 110, 111, 113, 113]
```

2026-12-01 98 → 2026-12-30 113（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `81c28e6a05c7` · [字段定义](../../DATASET.md)*
