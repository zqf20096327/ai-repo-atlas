# mishafyi/Apple-Docs-2.0-MCP

⭐ 32 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mishafyi/Apple-Docs-2.0-MCP) · [官网](https://www.npmjs.com/package/apple-docs-2.0-mcp) · 个人维护

**给 AI 编码助手接入 Apple 开发者文档的 MCP 服务器**

通过 Model Context Protocol 向 Claude、Cursor、VS Code、Zed 等 MCP 客户端提供 Apple 开发者文档访问：API 参考、人机界面指南、App Store Connect 帮助、示例代码及 1,700 场 WWDC 会议（含字幕与代码）。搜索复用 Apple 官网搜索服务，内置 338,609 页离线名称索引；WWDC 数据本地打包可离线读取。请求限速每分钟 100 次、按 URL 缓存（30 分钟至 1 小时）、失败自动重试。无 API key 要求。npm 分发，npx 一行启动；为 Apple Docs MCP 的 fork。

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

- 提供 7 个 MCP 工具：文档搜索、离线页面名称索引、页面读取、技术目录、WWDC 检索与详情等
- 1,700 场 WWDC 会议数据内置，其中 1,416 场含字幕、715 场含定时代码示例，离线可用
- 请求限速、按 URL 共享缓存与自动重试（207 项自动化测试）
- 无需 API key 或账户

## 适用场景

- 在 Cursor/Claude Code 里让 agent 直接查询 SwiftUI/UIKit API 文档再写代码
- 离线按名称定位 Apple 文档页面或框架符号
- 让 agent 引用 WWDC 会议字幕与代码解释新 API 用法
- 检索人机界面指南与 App Store Connect 提审流程资料

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: Apple Developer Documentation for AI assistants, through the Model Context Protocol: API reference, articles, sampl
> L25: Store Server API and others) and 1,700 WWDC sessions with their transcripts and code, in Claude, Cursor, VS Code or
> L287: │   ├── index.ts                    # MCP server and its search guide

## 星数曲线

```mermaid
xychart-beta
    title "mishafyi/Apple-Docs-2.0-MCP 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-25"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-26 26 → 2026-12-25 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5c18066574e` · [字段定义](../../DATASET.md)*
