# MikkoParkkola/trvl

⭐ 103 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护 · 中文 README

**面向 AI 助手的旅行搜索 MCP 服务器与 CLI：机票酒店火车租车轮渡与降价提醒**

单个 Go 二进制，以 MCP 服务器和独立 CLI（58 命令）两种形态运行，为本机上的 AI 客户端提供 `travel` 路由工具：合并去重并优化来自 Google Flights、Kiwi、Skiplagged、13 个免密钥酒店源、22 个地面交通源等的查询结果，含 36 个旅行技巧检测器（hidden-city、error-fare 等）。默认搜索无需个人 API key；部分源通过复用用户浏览器会话绕过 bot 保护，发布版每天发送一次可关闭的遥测心跳。只提供预订链接，不代订。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 个 MCP 工具 + 66 个旧别名，tools/list 体积缩小约 98.8%
- 默认搜索无需个人 API key，单一 Go 二进制本地运行
- 跨交通方式全程行程规划与省钱优化（shift-day、分拆航司、award sweet spots）
- 支持 10 个 MCP 客户端的自动安装检测

## 适用场景

- 让 Claude/Cursor 等 AI 助手直接搜索真实机票酒店报价
- 设置低价错误票价监控提醒
- 构建需要旅行意图搜索但不想接付费旅行 API 的应用

## 场景标签

 · 领域:旅行/信息检索工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L49: |**MCP tools**|1 smart `travel` router — a natural-language tool that advertises a single tool (~412 tokens) instea

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-24"]
    y-axis "stars" 94 --> 104
    line [95, 96, 97, 98, 99, 100, 102, 103, 103]
```

2026-11-25 95 → 2026-12-24 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `143169ce12dc` · [字段定义](../../DATASET.md)*
