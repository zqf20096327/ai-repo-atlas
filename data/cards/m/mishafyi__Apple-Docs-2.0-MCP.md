# mishafyi/Apple-Docs-2.0-MCP

⭐ 32 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/mishafyi/Apple-Docs-2.0-MCP) · [官网](https://www.npmjs.com/package/apple-docs-2.0-mcp) · 个人维护

**为 AI 助手接入 Apple 开发者文档的 MCP 服务器**

基于 Model Context Protocol 的文档检索服务器，供 Claude、Cursor、VS Code、Zed 等 MCP 客户端读取 Apple 开发者文档：覆盖 API 参考、Human Interface Guidelines、App Store Connect Help、示例代码教程，以及内置离线的 1,700 场 WWDC 演讲（1,416 份带时间戳转录、715 份代码示例）。提供搜索、按名查页、整页读取、框架目录等 7 个工具；文档页实时抓取 developer.apple.com 并按 URL 缓存，请求带重试与频率控制。无需 API key 或账号，通过 npx 以 npm 包形式分发。是 Apple Docs MCP 的 fork。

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

- 7 个 MCP 工具：搜索、文档地图、整页 Markdown 读取、WWDC 内容检索等
- 内置 WWDC 2014–2026 共 1,700 场演讲的转录与代码，离线可用
- search_docs_map 离线索引 338,609 个页面标题
- 无需 API key 或账号，npx 一条命令接入

## 适用场景

- 让编码 agent 查询 Swift/SwiftUI API 文档后再写代码
- 在 Claude Desktop 里按名称查找 Apple 框架符号或 HIG 条目
- 离线检索 WWDC 演讲转录与示例代码

## 场景标签

 · 领域:开发者工具/文档检索

## 证据(README 行号)

> L22: Apple Developer Documentation for AI assistants, through the Model Context Protocol: API reference, articles, sampl
> L24: Store Server API and others) and 1,700 WWDC sessions with their transcripts and code, in Claude, Cursor, VS Code or

## 星数曲线

```mermaid
xychart-beta
    title "mishafyi/Apple-Docs-2.0-MCP 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-13 26 → 2026-12-12 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4db42fa13973` · [字段定义](../../DATASET.md)*
