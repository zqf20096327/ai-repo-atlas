# artarasov/zenmoney-mcp

⭐ 22 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/artarasov/zenmoney-mcp) · 个人维护 · 中文 README

**把 ZenMoney 记账接入 MCP 客户端的服务器**

一个 MCP 服务器，使 ZenMoney 用户能通过 Claude Desktop、Cursor 等 MCP 兼容 AI 客户端以自然语言操作个人财务数据。提供 11 个工具：同步数据、列出账户/分类/商户、筛选查询交易，以及添加支出/收入/转账、修改与删除交易（删除需 confirm 参数且不可恢复）、按商户自动建议分类。无需克隆构建，通过 npx 在客户端配置中直接运行，token 可存于 OS keychain（MCPB 包方式），也可从源码构建。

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

- 11 个 MCP 工具：同步、查询、记账、转账、改删交易
- 支持 Claude Desktop（JSON 配置与 .mcpb 一键包）、Cursor、Claude Code 接入
- npx 免构建启动，token 经 zerro.app/token 获取并存入 OS keychain
- 交易按 id 批量改分类或删除，删除操作不可撤销

## 适用场景

- 用对话查询近 7 天支出或按日期区间列出交易
- 通过 AI 客户端快速记一笔咖啡支出或跨币种转账
- 批量修正交易分类、注释或删除重复记录

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: MCP server for ZenMoney — access your personal finance data from any MCP-compatible AI client (Claude Desktop, Curso
> L9: |`sync_data`|Sync data with ZenMoney (run first)|

## 星数曲线

```mermaid
xychart-beta
    title "artarasov/zenmoney-mcp 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-28"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-29 21 → 2026-12-28 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6deaaa43ae87` · [字段定义](../../DATASET.md)*
