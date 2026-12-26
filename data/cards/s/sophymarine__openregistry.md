# sophymarine/openregistry

⭐ 24 · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sophymarine/openregistry) · [官网](https://openregistry.sophymarine.com) · 组织维护

**供 AI 客户端实时查询全球政府公司注册数据的 MCP/API**

以 MCP 服务器（JSON-RPC over Streamable HTTP）与 API 形式提供 80+ 个国家官方政府公司注册数据的实时查询，工具覆盖公司搜索、profiles、高管、股东、charges、filings 与财务报表文档，返回未修改的原始响应（iXBRL/PDF/XBRL 字节）。支持跨司法辖区股权链路追踪，提供匿名免费层与付费 key 提升配额。README 给出 Claude Desktop/Claude Code/Gemini CLI 等客户端的接入配置；对法定受限辖区返回 501 与替代官方门户 URL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时直连政府注册机构 API，返回未经修改的原始数据与文档字节
- 覆盖 UK Companies House、法国 RNE、韩国 DART 等 80+ 辖区，支持跨辖区股权链查询
- 提供 10 个 Claude Agent Skills 与同名 MCP prompts（KYC、UBO 追踪、壳公司检测等）
- 结构化错误响应（429 限流 / 501 法定受限 / 上游错误）与推荐的客户端退避策略

## 适用场景

- 尽调时跨辖区追踪公司最终受益人所有权链
- 调查报道中读取公司原始申报文件与股东数据
- 反洗钱场景下筛查壳公司与复活公司模式

## 场景标签

 · 领域:企业数据/API 服务

## 证据(README 行号)

> L11: Real-time direct access to unmodified data and raw filings of about 80+ official government registries via MCP.
> L25: openregistry MCP server
> L31: Hosted endpoint: **`https://openregistry.sophymarine.com/mcp`**

## 星数曲线

```mermaid
xychart-beta
    title "sophymarine/openregistry 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e713180e35f5` · [字段定义](../../DATASET.md)*
