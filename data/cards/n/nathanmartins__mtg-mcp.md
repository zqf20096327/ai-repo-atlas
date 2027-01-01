# nathanmartins/mtg-mcp

⭐ 30 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nathanmartins/mtg-mcp) · [官网](https://pkg.go.dev/github.com/nathanmartins/mtg-mcp/v4) · 个人维护

**为 MCP 客户端提供万智牌卡牌与卡组数据的 Go 服务器**

以 Model Context Protocol 服务器形式提供的万智牌（Magic: The Gathering）数据工具：从 Scryfall 读取卡牌数据、裁定、赛制合法性、价格与图片；从 Moxfield、Archidekt 或粘贴文本获取卡组并按赛制规则校验；提供卡组分析（法术力基底概率、差一张成组合技、EDHREC 建议、预算）及meta数据、组合技、综合规则查询。围绕 Commander/Pauper Commander 构建，另覆盖 Pauper、Modern 等 60 卡赛制。以 Go 编写，可作为包被其他 Go 程序导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卡牌数据、裁定、价格与全赛制合法性查询（来源 Scryfall）
- Moxfield/Archidekt 卡组获取与赛制规则校验
- 卡组分析：法术力概率、组合技检测、EDHREC 建议、预算
- 内置引导构建 Commander 卡组的 prompts

## 适用场景

- 在 Claude Desktop 中查询万智牌卡牌裁定与价格
- 导入并校验 Commander 卡组是否符合规则
- 分析卡组的法术力基底与差一张的组合技
- 按预算规划 Commander 卡组

## 场景标签

 · 领域:游戏工具/LLM基础设施

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server for Magic: The Gathering: card data, rulings, prices, deck importing,
> L27: claude mcp add --transport stdio mtg-mcp "$(go env GOPATH)/bin/mtg-mcp" --scope user

## 星数曲线

```mermaid
xychart-beta
    title "nathanmartins/mtg-mcp 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-31 30 → 2027-01-01 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1052476c81f` · [字段定义](../../DATASET.md)*
