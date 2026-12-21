# tobyandrews1985/basketeer

⭐ 24 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tobyandrews1985/basketeer) · 个人维护

**面向开发者的 Tesco 超市账户 TypeScript SDK：用代码/终端/AI agent 完成购物**

逆向 Tesco GraphQL 网关（xapi.tesco.com）构建的非官方纯 HTTP SDK，覆盖搜索、营养数据结构化、购物篮、配送时段、订单生命周期与购物清单；登录走浏览器一次性铸会话（Akamai 防护），之后数据面全部为纯 fetch，1 req/s 限速并对 429/403 硬停止。内置 CLI 与 stdio MCP server（Claude 等 MCP 客户端可驱动购物，读写工具带注解，checkout 不付款，人工完成 3-D Secure）。MIT 许可，Node ≥18，附 75 个测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 营养数据归一化为 typed 宏量与微量营养素，可按其过滤与排序（匿名免费）
- stdio MCP server 使 Claude 或任意 MCP 客户端可运行购物流程
- 纯 HTTP GraphQL 数据面 + 浏览器仅用于登录与支付（checkout 停在支付 URL）
- 支持 UK（完整测试+实际使用）与 CZ（实验性、社区维护）两个市场

## 适用场景

- 用代码自动化自己账户的每周采购（搜索、加篮、订时段、下单）
- 让 Claude 等 MCP 客户端代为执行购物操作
- 按蛋白质/糖等营养指标过滤排序商品
- 管理订单修改、取消与复购（reorder）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Run your weekly shop from code, the terminal, or an AI agent. Everything but sign-in and payment is plain `fetch`, a
> L29: - **Agent-ready.** A stdio MCP server lets Claude or any MCP client run the shop. Read-only and destructive tools a
> L105: Tesco's website talks to a GraphQL gateway at `xapi.tesco.com`. basketeer speaks that protocol directly.

## 星数曲线

```mermaid
xychart-beta
    title "tobyandrews1985/basketeer 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-21"]
    y-axis "stars" 18 --> 25
    line [20, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-22 20 → 2026-12-21 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `abe5351159d4` · [字段定义](../../DATASET.md)*
