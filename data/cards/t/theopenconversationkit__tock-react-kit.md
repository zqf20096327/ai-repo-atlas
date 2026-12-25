# theopenconversationkit/tock-react-kit

⭐ 23 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/theopenconversationkit/tock-react-kit) · [官网](https://doc.tock.ai) · 组织维护

**把 Tock 聊天机器人嵌入网页的 React 组件库**

面向 Web 开发者的前端组件工具包，用于将 Tock 聊天机器人嵌入网页：提供脚本或 React 模块两种集成方式，通过 Bot API（支持 SSE）与后端机器人通信，内置对话界面组件与默认动画，支持主题样式定制、自定义渲染器及消息元数据处理。组件可整体使用或拆分复用，需配合以 API 模式运行的 Tock Bot 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脚本或 React 模块两种嵌入方式，非 React 应用可用 renderChat 渲染
- 通过 Bot API 连接 Tock bot，可用时启用 SSE 流式响应
- 支持 TockTheme 主题定制与文本/图片/按钮自定义渲染器
- 支持聊天级与消息级元数据处理及 localStorage 历史配置

## 适用场景

- 在企业官网中嵌入 Tock 对话机器人窗口
- 基于导出的组件自建聊天前端界面
- 按后端下发的元数据定制消息展示样式

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L21: A toolkit to easily embed Tock chatbots into Web pages.
> L25: - connection/dialog with a Tock bot using _Bot API_ (using SSE if available)
> L40: - Run a Tock Bot in API mode (NodeJS alternative)

## 星数曲线

```mermaid
xychart-beta
    title "theopenconversationkit/tock-react-kit 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `46da1253b6e3` · [字段定义](../../DATASET.md)*
