# wearetheone777/dumate2api

⭐ 87 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把五个上游服务统一转为三种协议 API 的本地网关**

基于 Node 的 API 网关，将百度搭子、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游通道统一转换为 OpenAI、Anthropic、Google 三种兼容协议（含 Responses 线格式），供 Codex CLI、Claude Code、cc-switch 等客户端使用；按模型名前缀路由通道，附带网页管理端管理账号、签到、积分与请求埋点，另提供 MCP stdio 与 CLI 两种免 HTTP 使用形态。凭证自持，不依赖官方客户端常驻；Windows 桌面后端链路仅搭子通道可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI / Anthropic / Google 三协议入口，含 responses 线格式、流式与原生工具调用
- 模型名前缀五通道分流，未知前缀返回 400 不静默回落
- 网页管理端覆盖仪表盘、签到、积分明细、请求日志与账号池管理
- MCP stdio / CLI 两种不经 HTTP 的使用形态

## 适用场景

- 让 Claude Code / Codex CLI 通过本地网关调用搭子等上游通道
- 集中管理多个上游账号的签到、积分与用量日志
- 在无图形界面的环境通过 MCP 或 CLI 直接问答

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L26: - **五通道前缀分流** —— 靠模型名前缀显式路由，未知前缀直接 400，不静默回落；另有 `qianfan/` 千帆原生透传（唯一支持 JSON mode 的端点）、`qwen-acp/` 千问 ACP 会话、`traeba

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 41 --> 91
    line [45, 48, 54, 55, 59, 60, 62, 68, 69, 70, 71, 77, 81, 82, 83, 84, 85, 86, 87]
```

2026-11-24 45 → 2026-12-23 87（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9b607a674a15` · [字段定义](../../DATASET.md)*
