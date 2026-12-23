# openai/mcp-extensions

⭐ 1,252 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/mcp-extensions) · 组织维护

**为开发者扩展 MCP 以构建 ChatGPT 原生插件**

OpenAI 发布的 MCP 扩展规范与 SDK，在 MCP 协议上增加 ChatGPT 专属能力，使开发者构建的应用可作为插件呈现于 ChatGPT 中。扩展能力包括侧边栏入口、自定义文件类型查看器、composer 中搜索插件资源并引用、以及缩略图选择式扩展表单。提供 TypeScript（@openai/mcp-extensions）与 Python（openai-mcp-extensions）SDK，附示例应用 Bits & Bolts 的源码作为集成参考，规范与最佳实践文档分别位于 docs/spec.md 与 docs/patterns.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 MCP 协议上定义 ChatGPT 专属扩展（侧边栏入口、文件处理器、composer mentions、扩展表单）
- 提供 TypeScript 与 Python 双语言 SDK
- 附 Bits & Bolts 示例应用源码展示实际集成方式
- 提供 spec/patterns/CHANGELOG 文档跟踪扩展规范与 API 变更

## 适用场景

- 将自有应用接入 ChatGPT 侧边栏入口
- 在 ChatGPT 中渲染自定义文件类型查看器
- 让用户在 composer 中搜索并引用插件资源

## 场景标签

 · 领域:LLM 基础设施/插件开发

## 证据(README 行号)

> L3: OpenAI MCP Extensions adds ChatGPT-specific capabilities to MCP so developers can build plugins that feel like nativ
> L47: - TypeScript: `@openai/mcp-extensions` for MCP servers and Apps.
> L48: - Python: `openai-mcp-extensions` for MCP servers.

## 星数曲线

```mermaid
xychart-beta
    title "openai/mcp-extensions 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1195 --> 1257
    line [1200, 1201, 1204, 1207, 1208, 1209, 1211, 1212, 1213, 1214, 1216, 1219, 1224, 1231, 1235, 1236, 1241, 1242, 1247, 1251, 1252]
```

2026-11-24 1,200 → 2026-12-23 1,252（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e1c61d6e551b` · [字段定义](../../DATASET.md)*
