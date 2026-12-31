# MikkoParkkola/trvl

⭐ 107 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**为 AI 助手提供真实旅行搜索的 MCP 服务器与 CLI**

以单个 Go 二进制运行的 MCP 服务器与 CLI：向 Claude、Cursor、Windsurf、Codex 等 MCP 客户端提供 1 个自然语言 travel 路由工具（兼容 66 个旧工具名），后端聚合航班、酒店、火车、巴士、渡轮、租车、价格提醒等数据源，并合并去重与优化（错峰日、拆分航司、隐藏城市等）。默认搜索无需个人 API key 与注册；支持两版 MCP 协议；自动读取浏览器会话 cookie 以绕过反爬是需知悉的机制；只提供预订链接，不代订。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 travel 路由工具，tools/list 体积缩减约 99%（约 450 tokens）
- 默认搜索无需个人 API key，多数源为免费公开端点
- 支持 MCP 2025-11-25 与 2026-07-28 两版协议
- trvl status 与本地 /dashboard 展示各数据源成功率、延迟与熔断状态

## 适用场景

- 让 AI 助手按预算规划包含机票、酒店与地面交通的完整行程
- 设置低价/error fare 提醒并在价格触发时收到通知
- 用里程/积分查询兑换甜点（award sweet spots）
- 为应用接入旅行搜索意图而无需付费旅行 API

## 场景标签

 · 领域:旅行/工具接入

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 95 --> 108
    line [96, 97, 98, 99, 100, 102, 103, 104, 106, 107, 107]
```

2026-12-02 96 → 2026-12-31 107（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `57a07101bf89` · [字段定义](../../DATASET.md)*
