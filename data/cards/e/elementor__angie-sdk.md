# elementor/angie-sdk

⭐ 28 · TypeScript · 推送 2026-12-17 · [GitHub](https://github.com/elementor/angie-sdk) · [官网](https://elementor.github.io/angie-sdk/demo/) · 组织维护

**WordPress 插件开发者接入 Angie AI 助手的 MCP SDK**

Elementor 发布的 JavaScript SDK，用于扩展 WordPress AI 助手 Angie 的能力。插件开发者用官方 TypeScript MCP SDK 编写 MCP Server，通过本 SDK 在浏览器中以 JS 模块运行（无需 PHP 或外部 SSE/HTTP MCP Server），并向 Angie 注册以被发现和调用。支持 Tools/Resources/Notifications/Sampling，不支持 Prompts、OAuth 2.0 外部认证、STDIO 传输；README 要求开发者自行实现后端权限校验与输入验证。通过 npm 安装，附带示例插件与嵌入聊天 UI 的 loadSidebarV2 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在浏览器中以 JS 模块运行 MCP Server，无需 PHP/外部服务器
- 通过 SDK 直接向 Angie 注册 MCP Server，无需外部 MCP Gateway
- 支持 Tools、Resources、Notifications 与经后端的 Sampling
- 提供 URL hash 深链触发与 loadSidebarV2 嵌入 Angie 聊天界面

## 适用场景

- 让 Angie 能调用我开发的 WordPress 插件功能
- 在自己网站的侧边栏/浮动聊天中嵌入 Angie UI
- 为插件编写 MCP 工具并调试注册与调用过程

## 场景标签

 · 领域:开发工具/AI 助手扩展

## 证据(README 行号)

> L5: **An SDK for extending Angie AI Assistant capabilities.**
> L7: This SDK enables you to create custom MCP servers that Angie can discover and use to run your plugin features.
> L17: Angie is built on an MCP-based architecture, enabling you to create custom MCP servers that expose your plugin's ca

## 星数曲线

```mermaid
xychart-beta
    title "elementor/angie-sdk 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-21 28 → 2026-12-20 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9491510064b3` · [字段定义](../../DATASET.md)*
