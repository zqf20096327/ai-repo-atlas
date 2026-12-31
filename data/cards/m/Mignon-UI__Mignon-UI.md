# Mignon-UI/Mignon-UI

⭐ 10 · JavaScript · NOASSERTION · 推送 2026-11-20 · [GitHub](https://github.com/Mignon-UI/Mignon-UI) · [官网](https://mignon-ui.github.io/Mignon-UI/) · 组织维护

**本地 AI 角色扮演前端客户端：多角色同房间对话**

基于 Tauri 与 React 构建的桌面角色扮演前端，支持在同一房间内与多个 AI 角色同时对话，角色按人设、上下文自动轮流发言，也可将角色卡设为用户自身人设。支持导入 .png V2 与 JSON 角色卡、绑定世界书（lorebook），内置故事记忆机制将关键事件总结为里程碑章节并做本地记忆检索。数据与 API key 存于本地数据库，默认零遥测、可完全离线运行。后端可接 Ollama、Kobold.cpp、OpenRouter 或任意 OpenAI 兼容服务；提供 Windows/macOS/Linux 安装包，源码构建需 Bun 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色大厅：角色按人设与上下文自然轮流发言
- 支持 .png V2 与 JSON 角色卡导入及世界书联动
- 故事记忆：关键事件总结为里程碑章节+本地记忆检索
- 离线优先：本地数据库存储，可经 Ollama/Kobold.cpp 完全离线运行

## 适用场景

- 在本地离线运行 AI 角色扮演与互动小说
- 多角色群聊式剧情体验，角色互相接话
- 导入已有 Tavern 角色卡与世界书继续使用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **The Local AI Roleplay Frontend Client.**
> L21:  <dd>Chat with multiple AI characters at the same time. Characters take turns naturally, talking to you and each ot
> L76: Mignon UI is a frontend client that connects to your choice of local or cloud AI backends. Here is how to configure

## 星数曲线

```mermaid
xychart-beta
    title "Mignon-UI/Mignon-UI 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ee2808db9063` · [字段定义](../../DATASET.md)*
