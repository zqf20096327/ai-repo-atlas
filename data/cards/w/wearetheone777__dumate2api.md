# wearetheone777/dumate2api

⭐ 86 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把五条国内 AI 上游转成 OpenAI/Anthropic/Google 三协议的网关**

本地运行的 Node 网关：把百度搭子、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游统一转成 OpenAI/Anthropic/Google 兼容 API（含 Responses 线格式），供 Codex CLI、Claude Code、cc-switch 等客户端调用。按模型名前缀分流通道，流式输出与工具调用透传；自带深色网页管理端处理账号、签到、积分、用量埋点，支持多账号轮询与故障转移。网关仅依赖 Node 内置模块，提供发行包、源码、Docker 三种部署方式，另附 MCP stdio 与 CLI 免 HTTP 形态；桌面后端链路仅限 Windows。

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

- 五条上游统一转 OpenAI/Anthropic/Google 三协议，含 Codex CLI 的 Responses 线格式
- 按模型名前缀显式路由，未知前缀直接 400 不静默回落
- 深色控制台管理账号池、签到、积分明细与请求埋点，admin/viewer 双角色
- 网关仅用 Node 内置模块，另提供 MCP stdio / CLI 两种免 HTTP 形态

## 适用场景

- 让 Codex CLI 或 Claude Code 通过本地网关调用国内通道的模型额度
- 集中管理多个上游账号的签到、积分与用量统计
- 在无 GUI 服务器上用 Docker 部署多协议 API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L25: - **三协议 + Responses** —— OpenAI / Anthropic / Google 全覆盖，含 Codex CLI 0.155+ 只认的 `responses` 线格式；流式输出、原生工具调用、图像输入、缓存

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 41 --> 90
    line [45, 48, 54, 55, 59, 60, 62, 68, 69, 70, 71, 77, 81, 82, 83, 84, 85, 86, 86]
```

2026-11-23 45 → 2026-12-22 86（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff65ddd19717` · [字段定义](../../DATASET.md)*
