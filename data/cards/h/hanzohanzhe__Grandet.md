# hanzohanzhe/Grandet

⭐ 2,105 · JavaScript · NOASSERTION · 推送 2026-11-07 · [GitHub](https://github.com/hanzohanzhe/Grandet) · [官网](https://grandet.ai) · 个人维护 · 中文 README

**帮 AI agent 用户查找并接入最便宜的模型 API**

Grandet 由 grandet.ai 价格数据支撑，提供 Agent Skill 与匿名远程 MCP server 两种形态：按官方 API、推理供应商与中转站的挂牌价比较同一模型的最低报价，列出免费额度（免费层、试用金、签到/免费分组），并可代为修改 Codex、Claude Code 等客户端的配置以接入所选 API（备份文件、确认后写入、可 undo）。仅按挂牌价排序，不评价站点质量；价格查询无需账号或 API key。git 安装需 Node.js 20+，无 Node 时可手动复制技能文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨官方、推理与中转供应商比较同一模型的挂牌价并给出最低几档
- 远程 MCP server 匿名可用，无需注册或 API key
- Skill 可自动改写客户端配置接入所选 API，支持备份与 undo
- 提供免费额度检索与中转术语（官转/逆向）词汇表

## 适用场景

- 在多个中转和官方渠道间为常用模型找最低挂牌价
- 查询无信用卡可用的免费 API 额度
- 让 agent 直接把选中的 API 接入 Codex/Claude Code 等编码工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Grandet compares listed API prices for each model across official APIs, inference providers and relay sites. Your 
> L10: |Remote MCP server|`https://grandet.ai/mcp` (Streamable HTTP, no sign-up, no API key)|
> L55: Tools: `grandet_find_cheapest_api`, `grandet_find_free_credits`, `grandet_resolve_model`, `grandet_quote_evidence`,

## 星数曲线

```mermaid
xychart-beta
    title "hanzohanzhe/Grandet 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1438 --> 2149
    line [1497, 1530, 1551, 1569, 1586, 1609, 1635, 1658, 1676, 1696, 1728, 1752, 1767, 1806, 1807, 1836, 1877, 1900, 1922, 1940, 1988, 2012, 2028, 2040, 2061, 2076, 2090]
```

2026-11-25 1,497 → 2026-12-24 2,090（+593）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `e9b10e4d3a25` · [字段定义](../../DATASET.md)*
