# MikkoParkkola/trvl

⭐ 107 · Go · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**给 AI 助手提供真实旅行搜索的 MCP 服务器与 CLI**

单个 Go 二进制，通过 MCP 协议向 Claude、Cursor、Windsurf、Codex 等客户端暴露 1 个自然语言 travel 路由工具（兼容 66 个旧工具名），可搜索机票、酒店、火车、巴士、轮渡、租车、价格提醒与天气等；默认搜索无需个人 API key，多数来源为免费公共端点，部分依赖复用浏览器会话 cookie 绕过反爬。结果合并去重并做分日改期、拆分航司等优化。提供 58 个命令的独立 CLI。仅提供预订链接，不代订。发布版发送可关闭的每日心跳遥测。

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

- 单二进制 MCP 服务器 + 58 命令的独立 CLI
- 默认搜索无需个人 API key 与注册
- 1 个 travel 路由工具，tools/list 体积约缩小 99%，兼容 66 个旧工具名
- trvl mcp install 自动检测 10 种 AI 客户端并完成接线

## 适用场景

- 让 AI 助手按预算和日期规划含机票酒店的整段行程
- 设置错误票价监控，价格低于阈值时收到提醒
- 在应用中集成旅行搜索意图而无需付费旅游 API

## 场景标签

 · 领域:旅行/搜索工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L49: |**MCP tools**|1 smart `travel` router — a natural-language tool that advertises a single tool (~450 tokens) instea

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 95 --> 108
    line [96, 97, 98, 99, 100, 102, 103, 104, 106, 107]
```

2026-12-01 96 → 2026-12-30 107（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8a24b9f53c50` · [字段定义](../../DATASET.md)*
