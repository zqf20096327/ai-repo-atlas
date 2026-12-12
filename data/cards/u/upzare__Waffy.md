# upzare/Waffy

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/upzare/Waffy) · [官网](https://waffy.io) · 个人维护

**面向浏览器用户的 AI 助手扩展：摘要、写作、研究与自动化**

Waffy 是一款 Apache 2.0 许可的开源 Chrome/Chromium 浏览器扩展，提供网页摘要与聊天、跨标签研究、页面内草拟改写、偏好记忆、可复用 Agent Skills（SKILL.md 导入）、MCP 服务器工具调用，以及基于截图定位元素的任务自动化。模型接入支持浏览器内置 AI、本地服务器（Ollama/LM Studio）或自带 API key 的云厂商，并按 Base/Search/Research/Planning/Execution 等阶段分别配置模型。可从 Chrome Web Store 安装或用 Bun 从源码构建；默认开启匿名使用统计，可在设置中关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SKILL.md 格式的可复用 Agent Skills 导入与调用
- 内置 MCP 客户端，可接入 Streamable HTTP 端点（None/Bearer/OAuth 认证）
- 七个阶段分别配置模型，本地端点与云厂商均可
- 自动化任务通过截图定位页面元素执行点击、输入、滚动等操作

## 适用场景

- 总结当前网页并对多个打开的标签页做跨页研究
- 在页面输入框中直接草拟回复、修正语法、调整语气
- 通过 /automate 让助手代填表单、点击流程、切换标签
- 接入 MCP 服务器在聊天中查询文档或更新其他应用记录

## 场景标签

`AI 助手` `浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Waffy** is a free, open-source AI browser assistant for Chrome and compatible Chromium browsers. Use it to summari
> L74: ## Supported providers
> L160: Yes. The extension is free under Apache 2.0. Cloud providers may charge for API usage.

## 星数曲线

```mermaid
xychart-beta
    title "upzare/Waffy 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 41 --> 70
    line [43, 44, 45, 46, 52, 58, 59, 64, 66, 68, 68]
```

2026-11-13 43 → 2026-12-12 68（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `291e33f4cdef` · [字段定义](../../DATASET.md)*
