# mishafyi/Apple-Docs-2.0-MCP

⭐ 32 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mishafyi/Apple-Docs-2.0-MCP) · [官网](https://www.npmjs.com/package/apple-docs-2.0-mcp) · 个人维护

**向 AI 助手提供 Apple 开发者文档检索的 MCP server**

基于 Model Context Protocol 的服务器，为 Claude、Cursor、VS Code、Zed 等 MCP 客户端提供 Apple 开发者文档访问：API 参考、Human Interface Guidelines、App Store Connect Help、示例代码，以及内置的 1,700 个 WWDC 会话（含 1,416 个逐段时间戳转录与 715 个代码示例）。提供 7 个工具：文档搜索、按名称离线查找 338,609 个页面、整页读取、框架目录、WWDC 检索等。文档页需联网抓取 developer.apple.com（限速、重试、URL 级缓存），WWDC 与文档地图离线读取。无需 API key 或账号，MIT 许可，通过 npx 运行。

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

- 7 个 MCP 工具：搜索、文档地图、整页读取、框架目录、WWDC 检索等
- 338,609 页离线索引与 1,700 个 WWDC 会话（转录/代码内置）
- URL 级共享缓存、100 次/分钟限速与失败重试
- 无需 API key 或账号

## 适用场景

- 让编码 agent 在写 Swift 代码时查阅 Apple API 原始文档
- 查找某 API 首次引入的 WWDC 会话及其代码
- 按名称定位 Info.plist 键或 App Store Connect 端点页面

## 场景标签

`编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L23: Apple Developer Documentation for AI assistants, through the Model Context Protocol: API reference, articles, sampl
> L269: |Tool|Returns|

## 星数曲线

```mermaid
xychart-beta
    title "mishafyi/Apple-Docs-2.0-MCP 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-23"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-24 26 → 2026-12-23 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `621747f0fe88` · [字段定义](../../DATASET.md)*
