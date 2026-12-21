# bnymnDev/shopware-mcp

⭐ 19 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/bnymnDev/shopware-mcp) · [官网](https://www.npmjs.com/package/shopware-mcp) · 个人维护 · 中文 README

**为 Shopware 6 店铺提供 AI 助手工具层**

shopware-mcp 是面向 Shopware 6 商店的 MCP 服务器，在 MCP host（Claude Desktop、Cursor、CODEX 等）与店铺 Admin API 之间提供约 20 个精选只读工具，覆盖商品、订单、客户、库存、文档、促销等实体；并提供结账模拟、店铺脉搏监测、促销检查、销售报告、18 项健康审计与 AI 购物代理 feed 生成。默认只读，写操作需显式启用并带 dry run 与写预算限制。通过 npm 安装，可在 MCP host 中以一行配置接入。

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

- 约 20 个精选工具以紧凑 JSON 返回，带 Criteria 过滤
- shop_audit 一次调用执行 18 项检查并输出优先级与示例
- 默认只读；写操作需 --allow-write，且每次写先展示 dry run
- 按已安装插件在启动时动态注册额外工具

## 适用场景

- 通过 MCP 助手查询与管理 Shopware 6 商店的订单和库存
- 每日生成商店简报与销售报告用于运营巡检
- 模拟顾客结账以排查促销码失效或不显示问题
- 为 AI 购物代理生成并校验商品 feed

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: shopware-mcp: the MCP server for Shopware 6
> L33: **shopware-mcp is that layer.** One small server that speaks MCP to the host
> L54: |**A brake**|Read-only unless you start it with `--allow-write`. Even then every write is a dry run that shows the 

## 星数曲线

```mermaid
xychart-beta
    title "bnymnDev/shopware-mcp 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-15", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `50d75f55ff17` · [字段定义](../../DATASET.md)*
