# turbot/steampipe-mcp

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/turbot/steampipe-mcp) · 组织维护

**让 AI 助手用自然语言探索和查询 Steampipe 云基础设施数据的 MCP 服务器**

一个 Model Context Protocol 服务器，连接 Claude Desktop、Cursor 等 AI 助手与 Steampipe 数据，提供只读 SQL 查询能力，覆盖 AWS、Azure、GCP 等 100+ 云服务插件。支持本地 Steampipe 实例（默认 localhost:9193）和 Turbot Pipes 云工作区两种后端。提供 5 个工具（查询、表列表、表详情、插件列表、插件详情）、best_practices 提示词和连接状态资源。需 Node.js v22+，本地使用需先启动 Steampipe 服务。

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

- 5 个 MCP 工具：SQL 查询、表列表/详情、插件列表/详情
- 支持本地 Steampipe 与 Turbot Pipes 工作区两种连接方式
- 内置 best_practices 提示词指导 LLM 编写 Steampipe SQL
- 所有查询强制只读，密码在状态资源中自动掩码

## 适用场景

- 用自然语言查询 AWS/Azure/GCP 资源清单
- 让 AI 助手分析安全合规问题（如密钥未轮换的 IAM 用户）
- 生成基础设施报告（如 EC2 实例及关联 EBS 卷）
- 排查资源成本与标签合规情况

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Steampipe Model Context Protocol (MCP) Server
> L3: Unlock the power of AI-driven infrastructure analysis with Steampipe! This Model Context Protocol server seamlessly 
> L97: - **steampipe_query**

## 星数曲线

```mermaid
xychart-beta
    title "turbot/steampipe-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-04 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0711456bb5b6` · [字段定义](../../DATASET.md)*
