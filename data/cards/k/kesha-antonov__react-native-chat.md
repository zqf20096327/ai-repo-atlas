# kesha-antonov/react-native-chat

⭐ 114 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**React Native/Expo/Web 聊天 UI 组件库，支持流式 AI 消息**

面向 React Native、Expo 与 Web 的聊天界面组件库，提供聊天列表、表情回应、滑动回复、语音/视频消息、照片查看器、链接预览、深色主题等功能；支持逐 token 流式渲染 AI 回复并带停止控件。TypeScript 编写，通过 npx expo install 安装并引入若干 peer 依赖；自称是 react-native-gifted-chat 的继任者，提供迁移指南与 codemod。后端需自行接入，文档托管在作者个人站点。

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

- 支持逐 token 流式渲染 AI 回复，带输入光标与停止控件
- 聊天列表、表情回应、滑动回复、语音/视频消息、照片查看器等完整聊天 UI 能力
- 兼容 Expo 与 react-native-web，TypeScript 完整类型定义
- 提供从 react-native-gifted-chat 的迁移指南与 codemod

## 适用场景

- 在 React Native 或 Expo 应用中搭建聊天界面
- 为接入 LLM 后端的助手应用渲染流式对话消息
- 需要深色主题、表情回应、语音消息等完整交互的 IM 界面

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12:  Chat UI for React Native, Expo and the web, with streaming AI messages. The most complete one
> L63: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control

## 星数曲线

```mermaid
xychart-beta
    title "kesha-antonov/react-native-chat 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 98 --> 115
    line [99, 100, 101, 103, 104, 106, 107, 108, 109, 110, 111, 113, 114, 114]
```

2026-12-03 99 → 2027-01-01 114（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `31aff2d35934` · [字段定义](../../DATASET.md)*
