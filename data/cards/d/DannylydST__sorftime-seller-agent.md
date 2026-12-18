# DannylydST/sorftime-seller-agent

⭐ 56 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DannylydST/sorftime-seller-agent) · [官网](https://open-intl.sorftime.com/?tag=REFOTllWSVA~) · 组织维护 · 中文 README

**面向电商卖家的 MCP 服务器：让 AI Agent 查询亚马逊等平台数据**

Sorftime 的 MCP 服务器，通过 133 个工具、8 个平台端点（Amazon/Walmart/TikTok Shop/Shopee/TEMU/1688/Mercado/social）向 MCP 兼容的 AI Agent 提供选品、竞品分析、关键词研究与社媒聆听数据，含 Hidden Profit Index 选品算法、亚马逊评论过滤、专利检索（数据来自 Zhihuiya）等工具。支持 Claude Code、Codex、Cursor、OpenClaw 等客户端，官方提供双站点注册与免费额度。数据调用消耗积分，提供 $29.9/mo 等付费方案，MIT 许可，需 Python 3.10+。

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

- 133 个 MCP 工具覆盖 8 个平台端点，单 Account-SK 共享配额
- 多站点全球上线规划工具对比 11 个站点的品类与价格带
- 自然语言关键词匹配、卖家画像、SP 广告结构逆向等工具
- 双通道数据接入：官方原生 MCP 服务或内置 bridge（install.py）

## 适用场景

- 用对话式 AI 做亚马逊选品与竞品调研
- 多平台（Shopee/TEMU/1688 等）卖家做市场情报分析
- 通过 Reddit/Quora 做海外需求聆听
- 检索亚马逊相关专利做合规排查

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: > Open source. Free trial. Works with any MCP-compatible AI agent — Claude Code, Codex, Cursor, Google Antigravity,
> L22: Sorftime Seller Agent MCP server
> L102: - **🌐 MCP split by platform (8 endpoints)**: Sorftime MCP now ships one endpoint per platform — `mcp.sorftime.com/

## 星数曲线

```mermaid
xychart-beta
    title "DannylydST/sorftime-seller-agent 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 47 --> 57
    line [48, 49, 50, 51, 52, 53, 54, 55, 56, 56]
```

2026-11-19 48 → 2026-12-18 56（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7b5de3dba51d` · [字段定义](../../DATASET.md)*
