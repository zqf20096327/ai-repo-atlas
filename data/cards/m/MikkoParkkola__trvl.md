# MikkoParkkola/trvl

⭐ 96 · Go · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**给 AI 助手接入实时旅行搜索的 MCP 服务器与 CLI**

单一 Go 二进制，本机运行，通过 MCP 向 Claude、Cursor、Windsurf、Codex 等客户端提供航班、酒店、火车、租车、渡轮、价格提醒等搜索：查询供应商来源后合并、去重并优化（拆分航司、换日定价、里程甜点），返回单个结果。以 1 个 travel 路由工具（约 378 token）替代逐域工具列表，兼容 66 个旧工具名。默认搜索无需个人 API key；部分被反爬保护的站点会读取本机浏览器会话 cookie，构建版每日发送一次心跳遥测，可用环境变量关闭。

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

- 1 个 travel 路由工具 + 66 个旧别名，tools/list 体积缩减约 98.9%
- 支持 MCP 2025-11-25 与 2026-07-28 两版协议握手
- 免费公共端点为主，默认搜索无需申请 API key
- brew 安装单二进制，trvl mcp install 自动配置 10 种客户端

## 适用场景

- 让已有 AI 助手搜索真实航班、酒店与地面交通而非猜测
- 按预算与日期让助手规划门到门的多模式行程
- 设置低价错价机票的价格监控与告警

## 场景标签

 · 领域:旅行/工具基础设施

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L49: |**MCP tools**|1 smart `travel` router — a natural-language tool that advertises a single tool (~378 tokens) instea

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-27", "2026-11-28"]
    y-axis "stars" 88 --> 97
    line [89, 90, 92, 89, 94, 93, 94, 95, 96, 96]
```

2026-10-26 89 → 2026-11-28 96（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d0c400bf6d33` · [字段定义](../../DATASET.md)*
