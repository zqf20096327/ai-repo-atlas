# csjoblom/musclesworked-mcp

⭐ 29 · TypeScript · MIT · 推送 2026-02-17 · [GitHub](https://github.com/csjoblom/musclesworked-mcp) · [官网](https://musclesworked.com) · 个人维护

**连接 MCP 客户端查询 856 种动作肌肉映射数据的 MCP server**

musclesworked.com 动作-肌肉映射 API 的 MCP server 封装：接入 Claude Desktop、Claude Code、Cursor 等 MCP 客户端，提供 6 个工具，覆盖按动作查主/次/稳定肌、按肌肉找动作、分析训练的覆盖与失衡、按肌肉重叠度找替代动作与名称检索。数据含 856 个动作、65 块肌肉、14 个肌群。运行需在 musclesworked.com/dashboard 获取 API key，通过 npx 启动，配置置于各客户端的 mcp.json 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 MCP 工具：肌肉查询、动作检索、训练分析、替代动作推荐
- 856 动作 / 65 肌肉 / 14 肌群的主/次/稳定肌激活数据
- 提供 Claude Desktop / Claude Code / Cursor 三种客户端配置方式
- 支持 API key 环境变量与 API base URL 覆盖

## 适用场景

- 让 AI 客户端回答某动作练到哪些肌肉
- 按目标肌群筛选动作并分析训练日的覆盖与失衡
- 为某动作查找肌肉重叠度高的替代动作

## 场景标签

 · 领域:健身/AI 工具接入

## 证据(README 行号)

> L3: MCP server for the musclesworked.com exercise-to-muscle mapping API.
> L5: Connects Claude Desktop, Claude Code, Cursor, and other MCP clients to 856 exercises and 65 muscles with detailed pr
> L25: claude mcp add musclesworked -- npx -y musclesworked-mcp --api-key mw_live_...

## 星数曲线

```mermaid
xychart-beta
    title "csjoblom/musclesworked-mcp 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 30
    line [13, 26, 29, 29]
```

2026-12-30 13 → 2027-01-02 29（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ed427cc5cd60` · [字段定义](../../DATASET.md)*
