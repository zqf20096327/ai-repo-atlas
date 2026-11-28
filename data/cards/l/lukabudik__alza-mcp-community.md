# lukabudik/alza-mcp-community

⭐ 103 · TypeScript · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/lukabudik/alza-mcp-community) · [官网](https://github.com/lukabudik/alza-mcp) · 个人维护 · 中文 README

**给 AI agent 提供 Alza.cz 电商接口的社区 MCP 服务器**

非官方的 Model Context Protocol 服务器，通过浏览器抓取与逆向移动/网页 API 让 Claude 等 MCP agent 搜索商品、查看详情评论、比价、查 AlzaBox 自提点；购物车与下单等账户操作放在默认关闭的 toolset 中，且变更类操作需先获取绑定参数、5 分钟过期的一次性 mutation token。基于 TypeScript/Playwright，npm 发布，内置 report_issue 自动脱敏生成 GitHub issue 草稿。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个领域工具按 toolset 分组，默认仅启用 catalog 与 auth 共 15 个
- 下单/购物车等变更操作需一次性确认 token（绑定参数、5 分钟过期）
- 通过 Playwright 无头浏览器与逆向移动/网页 API 读取 Alza 目录
- report_issue 自动脱敏并生成可执行的 GitHub issue 命令

## 适用场景

- 让 Claude 用自然语言搜索 Alza 商品并比较价格与评价
- 查询附近的 AlzaBox 自提点与配送选项
- 在预算内生成经过兼容性校验的 PC 装机清单

## 场景标签

 · 领域:电商/AI agent 工具

## 证据(README 行号)

> L14: `alza-mcp-community` is an unofficial **Model Context Protocol** server that gives Claude (or any MCP-aware agent) 

## 星数曲线

```mermaid
xychart-beta
    title "lukabudik/alza-mcp-community 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-23", "2026-11-28"]
    y-axis "stars" 87 --> 104
    line [88, 91, 92, 93, 88, 100, 101, 102, 103, 103]
```

2026-10-26 88 → 2026-11-28 103（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0a4258a7004f` · [字段定义](../../DATASET.md)*
