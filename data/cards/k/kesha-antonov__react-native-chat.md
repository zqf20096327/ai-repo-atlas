# kesha-antonov/react-native-chat

⭐ 100 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/kesha-antonov/react-native-chat) · [官网](https://kesha-antonov.com/react-native-chat) · 个人维护

**React Native/Web 开发者的聊天 UI 组件库，支持流式 AI 消息渲染**

面向 React Native 与 react-native-web 的聊天界面组件库，以 npm 包形式提供，可替代 react-native-gifted-chat（保持相同 IMessage 模型与 props，附 codemod 迁移命令）。功能包括聊天列表、emoji 回应、滑动回复、内置 emoji 键盘、图片/文件/位置消息、语音与圆形视频录制、链接预览、消息状态标记、明暗主题系统与组件级自定义；AI 相关能力为逐 token 的流式消息渲染（含打字光标与停止控制），由接入方自行提供后端与模型。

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

- 流式 AI 消息渲染：逐 token 显示，带打字光标与停止控制
- 兼容 react-native-gifted-chat 的 IMessage 模型与 props，提供 codemod 迁移
- 内置 emoji 键盘、附件菜单、语音/视频录制等媒体功能（随可选 peer 依赖启用）
- 四套外观预设与明暗主题 token，支持运行时切换

## 适用场景

- 在 Expo 或原生 React Native 应用中搭建聊天界面
- 给接入了大模型后端的应用渲染流式回复消息
- 从 react-native-gifted-chat 迁移到功能更多的聊天组件
- 需要语音留言、图片、位置等多媒体消息的客服或社交应用

## 场景标签

 · 领域:移动/Web 开发组件库

## 证据(README 行号)

> L12:  The most complete chat UI for React Native &amp; Web
> L56: - 🤖 **Streaming AI messages** - token-by-token replies with a typing caret and stop control
> L103: Kept in sync with upstream `react-native-gifted-chat`'s latest `master`, so you **keep everything it already has**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b501f091d275` · [字段定义](../../DATASET.md)*
