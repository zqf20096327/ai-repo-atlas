# wearetheone777/dumate2api

⭐ 71 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把五条国内 AI 助手通道转成三协议 API 的网关**

以 Node 实现的 API 网关：将百度搭子、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游统一转成 OpenAI/Anthropic/Google 兼容接口（含 Responses 线格式），按模型名前缀分流到对应通道，供 Codex CLI、Claude Code、cc-switch 等客户端调用。附带深色控制台管理账号池、签到、积分、请求埋点与密钥签发，另提供 MCP stdio 与 CLI 两种不经 HTTP 的形态。桌面后端链路仅 Windows 可用，其余平台走网页凭证。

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

- OpenAI/Anthropic/Google 三协议 + Responses 线格式端点
- 模型名前缀路由五通道，未知前缀返回 400 不静默回落
- 管理端支持账号池、签到、积分明细、请求日志与 API Key 签发
- MCP stdio / CLI 模式不经 HTTP，stdio 边界即信任边界

## 适用场景

- 让 Codex CLI 或 Claude Code 通过本地网关调用这些上游通道
- 集中管理多账号凭证、签到与积分消耗
- 统一为一个 API Key 对多通道模型的接入入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L26: - **五通道前缀分流** —— 靠模型名前缀显式路由，未知前缀直接 400，不静默回落；另有 `qianfan/` 千帆原生透传（唯一支持 JSON mode 的端点）、`qwen-acp/` 千问 ACP 会话、`traeba
> L179: |端点|协议|

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10 --> 76
    line [15, 22, 23, 24, 31, 34, 39, 40, 41, 42, 43, 45, 48, 54, 55, 59, 60, 62, 68, 69, 70, 71, 71]
```

2026-11-07 15 → 2026-12-07 71（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `723650fa5e2f` · [字段定义](../../DATASET.md)*
