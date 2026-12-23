# ollie-shop/discovery

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ollie-shop/discovery) · [官网](https://ollie.shop/discovery-ai) · 组织维护

**电商体验发现 agent 工具：分析数据并产出可检验的转化假设**

Rust 编写的 CLI+TUI 工具，将目标网页、分析数据源与 LLM agent 组合运行：读取 PostHog/Plausible 或本地数据文件，用 Playwright 驱动合成购物者浏览站点，按 profile 定义的方法论输出 report.json 与 report.md，包含度量标尺、缺口分解、分段、带证伪器与规模估算的假设及独立评审结论。当前为 alpha 状态，报告 schema 与 CLI 参数可能变动；合成购物者需 Node.js 与 Chrome，A/B 实验启动能力尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 产出带证伪器、三档规模估算与验证计划的分段假设报告
- 合成购物者经 Playwright MCP 驱动浏览器，带交易守卫（不下单不输支付信息）
- profile 为免重编译扩展点，内置 generic/commerce/saas/shopify/vtex
- 支持 Claude Code 插件、任意 MCP 客户端与 SKILL.md 集成

## 适用场景

- 诊断结账流程中特定用户分段的转化流失原因
- 让 agent 浏览店面并结合会话数据产出待验证假设
- 通过 MCP 将转化发现能力接入自有 agent 工作流

## 场景标签

`浏览器自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An open-source harness for experience discovery.**
> L50: A run produces `report.json` (a versioned contract — `discovery schema report`) and a
> L125: - **Your model.** `anthropic/…`, `openai/…`, `openrouter/…`, `deepseek/…`, `ollama/…`,

## 星数曲线

```mermaid
xychart-beta
    title "ollie-shop/discovery 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-12-05 18 → 2026-12-23 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dce50c2f0147` · [字段定义](../../DATASET.md)*
