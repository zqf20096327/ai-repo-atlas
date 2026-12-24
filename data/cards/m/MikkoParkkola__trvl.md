# MikkoParkkola/trvl

⭐ 103 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**为 AI 助手提供真实旅行搜索的 MCP 服务器与 CLI**

单个 Go 二进制，以 MCP 服务器与独立 CLI（58 条命令，表格/JSON 输出）两种形式运行于本机。合并 Google Flights、Kiwi、Skiplagged 及 23 个欧洲火车/巴士/轮渡源、13 个免密钥酒店源，做拆分航空、错峰日、隐藏城市等 36 类并行检测并给出节省金额。默认搜索无需个人 API key；部分酒店/铁路站点通过复用用户浏览器会话 cookie 绕过反爬（macOS 触发 Keychain 提示），发布版每日发送可关闭的心跳遥测。提供预订链接但不代订。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 个自然语言 travel 路由工具（~412 tokens）+66 个旧版兼容能力，tools/list 缩减约 98.8%
- 跨交通方式全程规划：机票、酒店、火车、巴士、轮渡、租车与换乘分段计价
- 支持两个 MCP 协议版本（2025-11-25 与 2026-07-28），适配 10 个 AI 客户端
- trvl mcp install 自动检测并接入 Claude Desktop/Code、Cursor、Windsurf、Codex 等

## 适用场景

- 让 AI 助手按预算与周末时间搜索并优化真实机票和酒店方案
- 监控特定航线的错误票价并在低于目标价时告警
- 用 CLI 查询欧洲跨模式交通与轮渡班次
- 构建需要旅行搜索意图但不想申请付费旅行 API 的应用

## 场景标签

 · 领域:旅行/开发者工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L54: |**CLI**|Standalone tool, 58 commands, table/JSON output|CLI.md|
> L77: trvl mcp install                       # auto-detects your AI client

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4677cb6edb1d` · [字段定义](../../DATASET.md)*
