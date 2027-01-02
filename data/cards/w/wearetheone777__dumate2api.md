# wearetheone777/dumate2api

⭐ 94 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**五条上游聚合为 OpenAI/Anthropic/Google 三协议 API 的网关**

Node.js 实现的 API 网关：把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 五条上游通道统一转换为 OpenAI / Anthropic / Google 兼容接口（含 Responses 线格式），供 Codex CLI、Claude Code、cc-switch 等客户端调用。按模型名前缀分流，未知前缀直接返回 400。附带深色管理控制台（仪表盘、用量统计、签到积分、账号管理、告警），并提供 MCP stdio 与 CLI 两种不经 HTTP 的使用形态。桌面后端链路仅限 Windows，其他平台走网页凭证。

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

- 五条上游通道统一转换为 OpenAI / Anthropic / Google 三协议接口，含 Responses 线格式
- 网关本体只用 Node 内置模块，凭证自持、无需官方客户端常驻
- 提供 MCP stdio（默认只读、写工具按 token 白名单）与 CLI 交互 REPL
- 深色控制台覆盖仪表盘、签到积分、倍率账本、告警事件流水与双角色账户管理

## 适用场景

- 在 Codex CLI / Claude Code 里调用百度搭子等国内上游模型
- Docker 部署到服务器统一管理多账号凭证池
- 通过 MCP 把上游模型挂进 Claude Desktop 等宿主
- 需要区分上游限流与网关限流的 429 诊断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **五条上游 → 三协议网关（含 Responses）。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 A
> L29: - **五通道前缀分流** —— 靠模型名前缀显式路由，未知前缀直接 400，不静默回落；另有 `qianfan/` 千帆原生透传（唯一支持 JSON mode 的端点）、`qwen-acp/` 千问 ACP 会话、`traeba

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 66 --> 96
    line [68, 69, 70, 71, 77, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 93, 94, 94]
```

2026-12-03 68 → 2027-01-02 94（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `333c506b72b4` · [字段定义](../../DATASET.md)*
