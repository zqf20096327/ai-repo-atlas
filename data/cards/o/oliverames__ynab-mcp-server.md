# oliverames/ynab-mcp-server

⭐ 53 · JavaScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/oliverames/ynab-mcp-server) · [官网](https://www.npmjs.com/package/@oliverames/mcp-server-for-ynab) · 个人维护

**让 AI 助手安全读写 YNAB 预算的本地 MCP 服务器**

以 stdio MCP 服务器形式为 YNAB 提供本地接口，将自然语言预算请求转换为结构化 API 调用，覆盖预算、交易、分类、账户与报表。默认仅注册 45 个只读工具，写操作需设置 YNAB_ALLOW_WRITES=1，并要求 preview_write_tool 预览、单次 previewToken 与 confirmed:true 人工确认；undo journal 记录受支持的变更，金额在美元与 YNAB milliunit 间自动转换。另有经 OAuth 登录的远程托管连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 67 个工具 + 4 个发现助手 + 6 个引导提示
- 默认只读（45 个只读操作），写操作需显式启用并逐次确认
- undo journal 记录变更，执行时重读状态拒绝不一致的 ID/数值
- 自动完成美元与 YNAB milliunits 的金额换算

## 适用场景

- 用自然语言查询本月某分类支出
- 让 AI 助手批量整理待审交易
- 在显式授权后记录转账与消费交易

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L27: Run YNAB through Claude Code, Codex, Hermes, Antigravity, or any stdio MCP host. For clients that need a remote URL
> L33: This server gives your AI assistant a local interface to YNAB's API, turning natural language into structured budge
> L39: Requires Node.js 20 or later for local use. Add this to an MCP client that supports stdio servers:

## 星数曲线

```mermaid
xychart-beta
    title "oliverames/ynab-mcp-server 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-21", "2026-12-01"]
    y-axis "stars" 39 --> 54
    line [40, 41, 42, 40, 46, 49, 52, 53, 53]
```

2026-10-29 40 → 2026-12-01 53（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1a40d2aee1d7` · [字段定义](../../DATASET.md)*
