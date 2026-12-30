# Artui/agents-web-components

⭐ 3 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Artui/agents-web-components) · [官网](https://artui.github.io/agents-web-components/) · 个人维护

**以单个 HTML 标签嵌入任意 AG-UI agent 的聊天组件库**

提供一组框架无关的 Web Components（custom elements），通过 <ag-ui-chat> 等标签为遵循 AG-UI 协议的服务端 agent 添加聊天界面，可在 React、Vue、Svelte、Angular 或无框架页面中使用。支持浏览器端注册的工具函数调用，破坏性操作运行前弹出确认。组件覆盖会话列表、多 agent 切换、MCP 连接器、技能/例程编辑器、文件上传、主题与国际化等。通过 npm 安装，也可使用免构建的 bundle 文件集。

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

- 单个 HTML 标签 <ag-ui-chat> 嵌入聊天面板，框架无关（React/Vue/Svelte/Angular/无框架）
- agent 可调用页面注册的浏览器端函数，破坏性操作前需用户确认
- 组件族覆盖 threads、agents、inbox、routines、skills、connectors、widgets 等 UI
- 提供 conformance kit（npx agui-conformance）校验服务端返回是否符合协议契约

## 适用场景

- 给自己的 AG-UI agent 网页加上聊天界面而不用绑定前端框架
- 在页面中注册浏览器端工具供 agent 调用并要求危险操作确认
- 为多 agent 应用搭建会话列表、收件箱与连接器管理等 UI

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: A chat panel for your AI agent, as one HTML tag.
> L15: that speaks the open AG-UI protocol. The agent can call functions you


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `48a145c99602` · [字段定义](../../DATASET.md)*
