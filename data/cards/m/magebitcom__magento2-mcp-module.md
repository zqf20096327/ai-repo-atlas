# magebitcom/magento2-mcp-module

⭐ 28 · PHP · MIT · 推送 2026-12-17 · [GitHub](https://github.com/magebitcom/magento2-mcp-module) · [官网](https://magebit.com/magento-mcp) · 组织维护

**Magento 2 的 MCP 服务器模块：让 AI agent 读写店铺数据**

以 composer 安装的 Magento 2 扩展，将店铺暴露为 MCP 服务器（POST /mcp JSON-RPC 端点），供任意 MCP 兼容 AI 客户端读取和变更客户、商品、CMS、订单等数据并获取报表。基础模块内置 bearer-token 与 OAuth 2.1 认证、按工具的管理员角色 ACL、两层写入开关、PII 脱敏审计日志、限速与来源白名单；领域功能由订单/目录/客户/库存/营销/税务/报表等可选子模块提供，可通过 config.php 按环境裁剪工具面。要求 Magento 2.4.x。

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

- POST /mcp JSON-RPC 端点，支持 bearer-token 与 OAuth 2.1 认证
- 按工具的管理员角色 ACL、两层写入开关与 PII 脱敏审计日志
- 九个子模块按需安装，config.php 可按环境裁剪工具面
- 含系统配置读写、cron 诊断与受限的日志读取工具

## 适用场景

- 让 AI 客户端查询和操作 Magento 店铺的订单、商品与客户数据
- 通过 AI 生成营销规则、优惠券码并拉取销售报表
- 按环境给不同管理角色开放不同范围的 MCP 工具

## 场景标签

 · 领域:电商/AI agent 接入

## 证据(README 行号)

> L13: Extensible Model Context Protocol server for Magento 2. Connect your store to any MCP-compatible AI agent — read an
> L15: The base module ships the transport, authentication, ACL, audit log, and tool registry, plus a small set of system 

## 星数曲线

```mermaid
xychart-beta
    title "magebitcom/magento2-mcp-module 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-10", "2026-12-19", "2026-12-23"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-24 25 → 2026-12-23 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7574c5e6b641` · [字段定义](../../DATASET.md)*
