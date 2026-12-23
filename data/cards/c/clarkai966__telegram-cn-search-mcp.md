# clarkai966/telegram-cn-search-mcp

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/clarkai966/telegram-cn-search-mcp) · [官网](https://souluo.org) · 个人维护 · 中文 README

**中文 Telegram 检索 MCP Server：让 AI 助手搜群/频道/网盘帖**

由搜罗 @souluo1bot 驱动的 MCP Server，提供两个工具：实时检索 316 万+ 中文 Telegram 群组/频道与网盘原帖（返回成员数、活跃度指标与直达链接），以及获取中文语言包、敏感内容解锁教程、假粉率体检与合约溯源入口。100% Python 标准库实现，零第三方依赖，通过 claude_desktop_config.json 等配置接入 MCP 客户端，数据来自外部 bot 服务而非本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search_chinese_telegram 实时检索中文群/频道/网盘原帖并返回活跃度指标
- get_telegram_setup_and_audit_guides 提供中文包、解锁教程、假粉率体检与合约溯源入口
- 100% Python 标准库实现，零第三方依赖
- 兼容 Claude Desktop、Cursor、Windsurf、Cherry Studio、Cline 等 MCP 客户端

## 适用场景

- 在 Claude Desktop 或 Cursor 中让 AI 助手检索中文 Telegram 群组/频道
- 查找网盘资源原帖直链
- 排查频道假粉率与合约喊单溯源
- 为 Telegram 群主获取增长工具箱入口

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: 零第三方依赖、开箱即用的 **中文 Telegram 群组/频道/网盘原帖实时检索 MCP Server**（全面兼容 Claude Desktop、Cursor、Windsurf、Cherry Studio、Cline 等所有 M
> L18: 100% Python 标准库实现，零外部依赖，直接加入 `claude_desktop_config.json` 或 Cursor MCP 配置：

## 星数曲线

```mermaid
xychart-beta
    title "clarkai966/telegram-cn-search-mcp 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `230bb772bd69` · [字段定义](../../DATASET.md)*
