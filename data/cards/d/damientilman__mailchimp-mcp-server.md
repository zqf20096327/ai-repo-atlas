# damientilman/mailchimp-mcp-server

⭐ 26 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/damientilman/mailchimp-mcp-server) · [官网](https://www.tilman.marketing) · 个人维护

**面向 MCP 客户端的 Mailchimp 营销 API 服务器（259 个工具）**

以 MCP 服务器形式封装 Mailchimp Marketing API：用 `requests` 直接调用 HTTP 接口（不依赖官方 Python 客户端），覆盖活动、受众、成员、细分、自动化、报告与完整电商读写等 259 个工具。支持多账号（按调用指定 account）、只读模式、dry-run 预览、结构化审计日志与每工具风险分级元数据，供外部 MCP 网关执行策略；提供工具子集配置以缩减发给模型的工具列表体积。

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

- 259 个工具覆盖 Mailchimp 活动/受众/报告/电商等完整 API 面
- 只读、dry-run、审计日志与每工具 read/write/destructive 风险分级
- 多账号支持：每次调用以 account 参数无状态选择目标账号
- MAILCHIMP_TOOLS 按风险层或工具名裁剪暴露给模型的工具列表

## 适用场景

- 通过 Claude Desktop/Cursor 等客户端用自然语言管理 Mailchimp 营销活动
- 以只读模式安全探索活动报告与受众数据
- 在一个服务器实例中管理多个 Mailchimp 账号
- 上线前用 dry-run 预览写入操作的效果

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: The most complete Model Context Protocol (MCP) server for the Mailchimp Marketing API: **259 tools** to query and m
> L29: Add it to your MCP client (Claude Desktop, Cursor, Cline, …):

## 星数曲线

```mermaid
xychart-beta
    title "damientilman/mailchimp-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b9b989105b6` · [字段定义](../../DATASET.md)*
