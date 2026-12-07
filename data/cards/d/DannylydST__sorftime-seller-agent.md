# DannylydST/sorftime-seller-agent

⭐ 54 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/DannylydST/sorftime-seller-agent) · [官网](https://open-intl.sorftime.com) · 组织维护 · 中文 README

**面向跨境电商卖家的 MCP 数据工具：让 AI Agent 直接查市场情报**

提供 132 个 MCP 工具、8 个平台端点（Amazon/Walmart/TikTok Shop/Shopee/TEMU/1688/Mercado/社交），覆盖选品、竞品分析、关键词研究、类目报告、卖家画像与专利检索等数据能力。需在 Sorftime 注册账号获取 Account-SK，按调用计费。支持双通道接入：官方原生 MCP 服务，或本地 bridge（install.py 自动检测 Claude Code/OpenClaw/Antigravity 等并写入配置）。从单一仓库可构建 8 个平台版技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 132 个 MCP 工具，8 个平台端点，一个账号 SK 跨端点共享配额
- 类目市场报告、VOC 分析、产品财务分析等分析技能
- install.py 自动检测 Claude Code/OpenClaw/Google Antigravity 并合并 MCP 配置（带时间戳备份）
- Amazon 专利工具套件：图片检索、关键词检索、详情查询（数据来自智慧芽）

## 适用场景

- 用自然语言让 AI Agent 查类目销量与垄断集中度
- 逆向分析竞品的 SP 广告结构与关键词
- 跨境卖家寻找高毛利 overlooked 产品
- 监控 Reddit/Quora 上的海外需求讨论

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: > Open source. Free trial. Works with any MCP-compatible AI agent — Claude Code, Codex, Cursor, OpenClaw, and more.
> L82: - **🔌 Dual-channel data access (v5.0.0)**: Channel A — one-key configure the official `sorftime-<platform>` native 
> L88: - **🌐 MCP split by platform (8 endpoints)**: Sorftime MCP now ships one endpoint per platform — `mcp.sorftime.com/{

## 星数曲线

```mermaid
xychart-beta
    title "DannylydST/sorftime-seller-agent 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-07"]
    y-axis "stars" 38 --> 55
    line [39, 44, 45, 47, 48, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-07 39 → 2026-12-07 54（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bdbca5562132` · [字段定义](../../DATASET.md)*
