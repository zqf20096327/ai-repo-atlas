# wearetheone777/dumate2api

⭐ 89 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**五上游转 OpenAI/Anthropic/Google 三协议的 API 网关**

基于 Node.js 的 API 网关，把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游统一转成 OpenAI / Anthropic / Google 兼容协议，供 Codex CLI、Claude Code、cc-switch 等客户端调用。按模型名前缀分流到对应通道，签发自有 API Key 鉴权，附带深色网页管理端管理账号池、签到、积分与请求埋点，另提供 MCP stdio 与 CLI 两种免 HTTP 形态。桌面后端链路仅 Windows 可用；macOS/Linux 走网页凭证。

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

- 五条上游通道按模型名前缀分流，未知前缀直接 400
- 网关本体只用 Node 内置模块，零第三方依赖
- 网页管理端覆盖账号池、签到积分、用量统计与风控配置
- MCP stdio / CLI 免 HTTP 使用形态，本机直连

## 适用场景

- 让 Codex CLI / Claude Code 通过本地网关调用百度搭子等上游
- 集中管理多账号凭证、签到与积分额度
- 用一套 OpenAI 兼容接口统一访问多个国内 AI 助手服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L25: - **三协议 + Responses** —— OpenAI / Anthropic / Google 全覆盖，含 Codex CLI 0.155+ 只认的 `responses` 线格式；流式输出、原生工具调用、图像输入、缓存

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 51 --> 92
    line [54, 55, 59, 60, 62, 68, 69, 70, 71, 77, 81, 82, 83, 84, 85, 86, 87, 88, 89]
```

2026-11-26 54 → 2026-12-25 89（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79dac086d465` · [字段定义](../../DATASET.md)*
