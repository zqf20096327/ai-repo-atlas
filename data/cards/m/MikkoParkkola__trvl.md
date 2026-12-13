# MikkoParkkola/trvl

⭐ 102 · Go · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**给 AI 助手提供真实旅行搜索的 MCP 服务器与 CLI**

单二进制 Go 程序，以 MCP 服务器和独立 CLI 两种形态运行，向 Claude、Cursor、Windsurf、Codex 等 MCP 客户端提供机票、酒店、火车、租车、轮渡、巴士、价格提醒等实时搜索。机制上只暴露 1 个自然语言 travel 路由工具（约 412 tokens）并保留 66 个旧工具名兼容；默认搜索无需个人 API key，部分受 bot 保护的数据源复用用户浏览器会话 cookie。支持 2025-11-25 与 2026-07-28 两个 MCP 协议版本。不执行预订，仅返回结果与预订链接。免费供非商业用途使用。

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

- 1 个 travel 路由工具替代全量工具列表，tools/list 体积缩小约 98.8%
- 机票合并 Google Flights、Kiwi、Skiplagged；欧洲 23 个火车/巴士/轮渡数据源
- 36 个并行省钱检测器（hidden-city、positioning、error-fare 等）与分程比价
- trvl mcp install 自动识别 10 种 AI 客户端并完成接线

## 适用场景

- 让 AI 助手按预算搜索并组合真实机票与酒店方案
- 设置低价航线监控，价格低于阈值时收到提醒
- 在自建应用中接入旅行搜索而不申请付费旅行 API

## 场景标签

 · 领域:旅行/搜索工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L80: Restart your client. `trvl mcp install --client <name>` targets a specific one (10 supported: Claude Desktop/Code, 

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 92 --> 103
    line [93, 94, 95, 96, 97, 98, 99, 100, 102, 102]
```

2026-11-14 93 → 2026-12-13 102（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b04eca25915f` · [字段定义](../../DATASET.md)*
