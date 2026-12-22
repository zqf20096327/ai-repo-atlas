# ZenRows/cli

⭐ 19 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ZenRows/cli) · [官网](https://docs.zenrows.com/cli/introduction) · 组织维护

**给 AI agent 提供受保护网页数据访问的 ZenRows CLI 与 MCP 层**

以零依赖 CLI（zenrows）形式封装 Zenrows 云服务的四类原语：Fetch 抓取受保护页面、Extract 输出结构化数据（JSON/CSS/Markdown）、Batch 大规模作业、Browser Sessions 真实云浏览器，另有 crawl 命令收集链接。附带 skills、templates、workflows、recipes、evals 资产注册表与 MCP 配置，可写入 Claude Code、Codex、Cursor 等 agent 客户端。首次调用自动创建免费账户，无需预先提供 API key；本地能力矩阵在每次云调用前校验命令可用性。npm 全局安装，也可用 npx 免安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fetch/extract/batch/crawl/browser 五类命令对接 Zenrows 云 API
- zenrows init 为多个 agent 客户端生成 MCP 配置
- 首次调用自动开通免费账户，无需预先 API key
- 本地能力矩阵与批处理规格校验、额度估算（无 key 可用）

## 适用场景

- 让 agent 抓取有反爬保护的网页并输出结构化数据
- 批量处理数千到上百万 URL 的抓取作业
- 在 agent 客户端中配置 Zenrows MCP 服务器

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Zenrows CLI is the open-source command-line, MCP, skills, templates,
> L15: (skills, templates, workflows, recipes, evals) and MCP configuration for popular
> L42: |`zenrows mcp`|MCP: set up the Zenrows MCP server in your client, remote or local|**available**: `https://mcp.zenro

## 星数曲线

```mermaid
xychart-beta
    title "ZenRows/cli 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-22"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-23 18 → 2026-12-22 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f057ca635f26` · [字段定义](../../DATASET.md)*
