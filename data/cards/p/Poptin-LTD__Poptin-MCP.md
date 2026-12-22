# Poptin-LTD/Poptin-MCP

⭐ 37 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Poptin-LTD/Poptin-MCP) · [官网](https://poptin.com/) · 组织维护

**Poptin 官方 MCP 服务器：用 AI 管理邮件营销与表单**

Poptin 官方托管的 MCP 服务器，将用户的 AI 客户端连接到 Poptin 账户，通过自然语言创建与发送邮件营销活动、分析 popup 与表单的浏览/转化数据、构建受众分层、管理联系人属性与订阅主题。采用 Streamable HTTP 传输与 OAuth 认证，服务器由 Poptin 托管无需本地安装；当前版本仅支持管理已存在的 popup 与表单，不支持通过 MCP 创建或编辑其视觉设计；发送与破坏性操作需显式确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OAuth 认证的远程 MCP 服务器，Poptin 托管、无需安装
- 自然语言创建/发送/排期邮件营销活动并支持测试发送
- 分析 popup 与表单的浏览量、转化数与转化率
- 构建与管理受众分层及联系人属性

## 适用场景

- 查询表现最好的 popup 与表单并按设备拆解转化数据
- 通过对话准备并确认发送邮件营销活动
- 保存可复用的订阅受众分层
- 重命名、暂停或恢复现有的 popup 与表单

## 场景标签

 · 领域:营销自动化/SaaS 集成

## 证据(README 行号)

> L17: **Poptin MCP is the official connection between your AI agent and your
> L44: Poptin hosts the server. Sign in with OAuth, choose your account, and get started.
> L99: The current release works with existing popups and forms. Creating popups or

## 星数曲线

```mermaid
xychart-beta
    title "Poptin-LTD/Poptin-MCP 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-23 36 → 2026-12-22 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `de74c1765c8f` · [字段定义](../../DATASET.md)*
