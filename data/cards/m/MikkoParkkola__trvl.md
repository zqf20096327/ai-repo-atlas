# MikkoParkkola/trvl

⭐ 102 · Go · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/MikkoParkkola/trvl) · [官网](https://mikkoparkkola.github.io/trvl/) · 个人维护

**给 AI 助手接入实时旅行搜索的 MCP server 与 CLI**

单一 Go 二进制，通过 MCP 向 Claude、Cursor、Windsurf、Codex 等客户端提供 travel 路由工具，覆盖机票、酒店、火车、巴士、轮渡、租车、价格提醒、里程兑换与天气等查询；合并、去重并优化多源结果后返回单一答案。默认搜索无需个人 API key 与注册，部分受 bot 保护的站点会复用本机浏览器会话 cookie。另含 58 命令的独立 CLI；仅提供预订链接，不代为预订。免费用于非商业用途。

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

- 1 个 travel 路由工具 + 66 个旧版兼容别名，tools/list 体积缩减约 98.8%
- 默认搜索无需个人 API key，支持 brew/二进制/Docker 安装
- 23 个欧洲地面交通源、13 个免 key 酒店源，多源并发并按 provider 输出超时与状态码
- 提供隐藏城市、分程航司、里程甜点等 36 类并行检测器

## 适用场景

- 让 AI 助手按预算规划真实可订的行程
- 监控特定航线错误票价并在低于阈值时提醒
- 为需要旅行意图的应用接入免付费 travel API 的搜索能力

## 场景标签

 · 领域:旅行/搜索工具

## 证据(README 行号)

> L20: **Ask your AI assistant to plan a real trip, and it actually can.** trvl gives Claude, Cursor, Windsurf, Codex, or 
> L31: trvl is a single binary that runs on your machine. Your AI client talks to it over MCP; it queries flight, hotel, t

## 星数曲线

```mermaid
xychart-beta
    title "MikkoParkkola/trvl 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 94 --> 103
    line [95, 96, 97, 98, 99, 100, 102, 102]
```

2026-11-20 95 → 2026-12-19 102（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3ca84e9c14c1` · [字段定义](../../DATASET.md)*
