# MikkoParkkola/trvl

⭐ 103 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护 · 中文 README

**给 AI 助手接入真实旅行搜索的 MCP 服务器与 CLI**

单一 Go 二进制的旅行搜索 MCP 服务器与 CLI，供 Claude、Cursor、Windsurf、Codex 等 MCP 客户端调用。默认搜索无需个人 API key 与注册；通过复用浏览器已有会话绕过部分站点的反爬保护，故启动时会读取浏览器 cookie（macOS 触发 Keychain 提示）。核心机制是 1 个自然语言 travel 路由工具（约 412 token）替代全量工具列表，兼容 66 个旧工具名；合并多个航班/酒店/地面交通来源并做拆分航司、错峰日期等优化。提供 58 命令的 CLI、发布版每日心跳遥测（可关闭）。不代订，只给预订链接。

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

- 1 个 travel 路由工具替代全量 tools/list，footprint 缩小约 98.8%，兼容 66 个旧工具名
- 默认搜索无需个人 API key，酒店 13 个无 key 来源，22 个火车/巴士/轮渡 provider
- 36 个并行省钱检测器（hidden-city、positioning、error-fare 等）与价格告警
- 支持 MCP 2025-11-25 与 2026-07-28 两个协议版本，trvl mcp install 自动配置 10 种客户端

## 适用场景

- 让 Claude/Cursor 等助手直接搜索真实航班、酒店与火车并给出优化方案
- 用自然语言设置低价错误票价告警
- 构建需要旅行搜索能力但不想接付费旅行 API 的应用
- 用 CLI 以表格/JSON 输出查询行程价格

## 场景标签

 · 领域:旅行/开发者工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L49: |**MCP tools**|1 smart `travel` router — a natural-language tool that advertises a single tool (~412 tokens) instea

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-25"]
    y-axis "stars" 94 --> 104
    line [95, 96, 97, 98, 99, 100, 102, 103, 103]
```

2026-11-26 95 → 2026-12-25 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b9e5c01e12bd` · [字段定义](../../DATASET.md)*
