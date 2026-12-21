# OrellBuehler/paperless-mcp

⭐ 38 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OrellBuehler/paperless-mcp) · [官网](https://www.npmjs.com/package/@orellbuehler/paperless-mcp) · 个人维护

**把 Paperless-ngx 文档库接入 AI 助手的 MCP server**

以 Model Context Protocol server 形式将 Paperless-ngx REST API 暴露为 135 个工具，让 Claude 等 MCP 客户端执行文档检索、上传、打标、批量编辑、邮件规则与分享链接等操作。默认关闭的语义检索可用 OpenAI 或 Ollama 嵌入并本地存于 sqlite-vec。1.10 版由 TypeScript 重写为 Rust 原生二进制，启动 4 ms、常驻约 9 MB 内存。提供 stdio 与多用户 HTTP 两种传输，REST API 版本被固定以兼容 Paperless-ngx 2.x/3.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Paperless-ngx REST API 暴露为 135 个 MCP 工具
- 可选语义检索：OpenAI/Ollama 嵌入 + 本地 sqlite-vec，无外部向量库
- Rust 原生二进制，启动 4 ms、常驻约 9 MB 内存
- 支持 stdio 单用户与 HTTP 多用户（各用自有 token 鉴权）

## 适用场景

- 让 Claude 按内容检索发票/合同并自动打标归档
- 让 AI 处理收件箱中缺少 correspondent 或类型的文档
- 自托管 Paperless-ngx 的个人或团队接入 AI 助手
- 对整个文档库做无需关键词匹配的语义搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Connect AI agents to Paperless-ngx. This Model Context Protocol server exposes the Paperless-ngx REST API as 135 too
> L11: Works with any MCP client: Claude Code, Claude Desktop, Ontheia, or your own agent.

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/paperless-mcp 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 39
    line [25, 26, 29, 31, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-22 25 → 2026-12-21 38（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `df9c211dfefc` · [字段定义](../../DATASET.md)*
