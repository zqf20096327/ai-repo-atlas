# MikkoParkkola/trvl

⭐ 104 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**给 AI 助手提供真实旅行搜索的 MCP server 与 CLI**

单个 Go 二进制，可作为 MCP server 接入 Claude、Cursor、Windsurf、Codex 等 MCP 兼容客户端，也提供含 58 条命令的独立 CLI。默认搜索无需个人 API key 与注册，合并机票、酒店、火车、公交、轮渡、租车、价格提醒、天气等来源后去重与优化。以 1 个 travel 路由工具替代完整工具列表以缩减 tools/list 体积，保留 66 个旧名兼容能力。不执行预订，仅提供预订链接；默认路径向遥测端点发送每日心跳，可关闭。非商业使用免费。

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

- 1 个 smart travel 路由工具 + 66 个旧名兼容能力，tools/list 占用缩减约 98.8%
- 默认搜索无需个人 API key，合并 Google Flights、Kiwi、Skiplagged 等 13 个免密酒店源
- 支持 2025-11-25 与 2026-07-28 两个 MCP 协议版本
- trvl mcp install 自动检测并配置 10 种 AI 客户端

## 适用场景

- 让 AI 助手搜索并比较真实机票、酒店与火车票价
- 创建价格提醒，在票价低于阈值时收到通知
- 按偏好档案（常用机场、常旅客等级）定制行程搜索

## 场景标签

 · 领域:旅行搜索工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t
> L49: |**MCP tools**|1 smart `travel` router — a natural-language tool that advertises a single tool (~412 tokens) instea

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-26"]
    y-axis "stars" 95 --> 105
    line [96, 97, 98, 99, 100, 102, 103, 104]
```

2026-11-27 96 → 2026-12-26 104（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `360aed4fee87` · [字段定义](../../DATASET.md)*
