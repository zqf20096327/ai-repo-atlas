# MikkoParkkola/trvl

⭐ 107 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**旅行搜索 MCP 服务器+CLI：让 AI 助手查真实机票酒店**

单二进制 Go 程序，通过 MCP 协议向 Claude、Cursor、Windsurf、Codex 等客户端提供旅行搜索能力，覆盖机票、酒店、火车、巴士、轮渡、租车、价格提醒、里程优惠与天气信息。默认搜索无需个人 API key 与注册，多数来源为免费公共端点；受反爬保护的站点复用用户已有浏览器会话 cookie。核心是一个自然语言 travel 路由工具（约 450 tokens），兼容 66 个旧工具名，支持两代 MCP 协议版本；提供 58 条命令的独立 CLI。提供 booking 链接但不代订。发布版默认发送可关闭的心跳遥测。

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

- 单一 smart travel 路由工具，tools/list 体积约缩小 99%
- 默认搜索无需个人 API key，多来源合并、去重并优化比价
- 读浏览器 cookie 绕过反爬，行为在 README 中显式声明
- 内置 36 个省钱检测器（hidden-city、error-fare 等）

## 适用场景

- 让 AI 助手按预算规划真实可预订的行程
- 监控错误票价并在低于目标价时提醒
- 在自建应用中集成旅行搜索而不用付费旅行 API

## 场景标签

 · 领域:旅行/搜索工具集成

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 96 --> 108
    line [97, 98, 99, 100, 102, 103, 104, 106, 107, 107]
```

2026-12-03 97 → 2027-01-01 107（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c3f784799a90` · [字段定义](../../DATASET.md)*
