# turbot/steampipe-mcp

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/turbot/steampipe-mcp) · 组织维护

**连接 Claude 等 AI 助手与 Steampipe 云数据的 MCP 服务器**

Turbot 开源的 Model Context Protocol 服务器，在 AI 助手与 Steampipe 数据之间架桥：提供 steampipe_query（PostgreSQL 语法只读 SQL）、表/插件列表与详情查询等工具、best_practices 提示词及连接状态资源。支持本地 Steampipe 实例与 Turbot Pipes 云工作区两种后端，通过 npx 运行，配置写入 Claude Desktop、Cursor 等 AI 助手的 MCP 配置文件。前置要求 Node.js v22+，本地模式需先运行 Steampipe 服务；所有查询为只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 steampipe_query、表列表、插件详情等 5 个 MCP 工具与 best_practices 提示词
- 支持本地 Steampipe 安装与 Turbot Pipes 工作区两种连接方式
- 覆盖 AWS、Azure、GCP 及 100+ 云服务数据源
- 所有查询只读，使用 PostgreSQL 语法

## 适用场景

- 用自然语言查询和分析云基础设施资源
- 通过 AI 助手做安全与合规检查（如未轮换的 IAM 密钥）
- 生成基础设施资源清单报告
- 让 LLM 辅助编写和调试 Steampipe SQL 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Steampipe Model Context Protocol (MCP) Server
> L3: Unlock the power of AI-driven infrastructure analysis with Steampipe! This Model Context Protocol server seamlessly 
> L95: ### Tools

## 星数曲线

```mermaid
xychart-beta
    title "turbot/steampipe-mcp 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-22 48 → 2026-12-21 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `58840be2d50f` · [字段定义](../../DATASET.md)*
