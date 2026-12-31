# wearetheone777/dumate2api

⭐ 93 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把百度搭子等五上游转成三协议 API 的本地网关**

以 Node 运行的 API 网关，将百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游通道统一转成 OpenAI / Anthropic / Google 兼容接口（含 Responses 线格式），供 Codex CLI、Claude Code、cc-switch 等客户端接入；靠模型名前缀路由到各通道，未知前缀返回 400。附带深色网页管理端，覆盖账号池、签到与积分明细、请求埋点、告警与备份；另提供 MCP stdio 与 CLI 两种不经 HTTP 的形态。桌面后端链路仅限 Windows，macOS/Linux 走网页凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五条上游通道 → OpenAI / Anthropic / Google 三协议兼容输出，含 Codex CLI 使用的 Responses 格式
- 模型名前缀显式路由，未知前缀直接 400 不静默回落
- 网页管理端：账号池、签到积分、请求日志、429 来源标记与告警流水
- 提供 MCP stdio / CLI 形态，不经 HTTP 且无需 API Key 鉴权

## 适用场景

- 让 Codex CLI / Claude Code 通过本地网关调用百度搭子等上游账号
- 集中管理多个上游账号的签到、积分与额度用量
- 在局域网内为多个客户端统一签发 API Key 并审计请求日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L120: |9080|网关（OpenAI / Anthropic / Google）|

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 57 --> 96
    line [60, 62, 68, 69, 70, 71, 77, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 93]
```

2026-12-01 60 → 2026-12-31 93（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7971ee1268f1` · [字段定义](../../DATASET.md)*
