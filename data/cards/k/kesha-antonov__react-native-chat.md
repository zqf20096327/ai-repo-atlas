# kesha-antonov/react-native-chat

⭐ 108 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**React Native/Web 聊天 UI 组件库，支持流式 AI 消息**

面向 React Native 与 Web 开发者的聊天界面组件库，提供消息列表、表情回应、滑动回复、快捷回复、图片/视频/语音消息、链接预览、深色模式主题、i18n 等功能，并支持逐 token 的流式 AI 回复展示（带打字光标与停止控件）。TypeScript 编写、兼容 Expo，可作为 react-native-gifted-chat 的直接替换，附 codemod 迁移命令。安装通过 npx expo install 一条命令完成，需搭配 reanimated 等同伴库。AI 能力限于消息的流式渲染，模型接入由开发者自行实现。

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

- 流式 AI 消息渲染：逐 token 显示、打字光标与停止控件
- 消息列表/表情回应/滑动回复/图片查看器/语音视频录制等完整聊天 UI
- gifted-chat 的 drop-in 替换，提供 codemod 一键迁移
- TypeScript 定义完整，支持 Expo 与 react-native-web

## 适用场景

- 为 React Native 应用搭建聊天界面并接入自己的 LLM 后端
- 从 react-native-gifted-chat 迁移升级
- 构建带表情回应、语音消息的客服或社区聊天

## 场景标签

 · 领域:移动开发/前端组件库

## 证据(README 行号)

> L12:  The most complete chat UI for React Native &amp; Web
> L64: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control

## 星数曲线

```mermaid
xychart-beta
    title "kesha-antonov/react-native-chat 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 89 --> 109
    line [90, 93, 95, 96, 97, 98, 99, 100, 101, 103, 104, 106, 107, 108, 108]
```

2026-11-19 90 → 2026-12-18 108（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `759f0dc69e91` · [字段定义](../../DATASET.md)*
