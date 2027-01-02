# 12errh/zen-proxy

⭐ 172 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/12errh/zen-proxy) · 个人维护

**本地代理：让任意编码 agent 使用 OpenCode Zen 免费模型**

运行在本机的代理服务，将 OpenCode Zen 网关的免费模型以 OpenAI 与 Anthropic 兼容接口暴露给任意编码 agent（Claude Code、Cline、Roo Code、Continue、Aider 等）。通过捕获并注入 OpenCode CLI 的 wire 身份、harness 前言与工具清单绕过网关的非 CLI 客户端限制，提供模型回退、别名、每调用者会话轮换与仪表盘。需 Bun 1.2+，零依赖，脚本一键安装；匿名免费额度按 IP 共享，可能饱和，可自带 Zen key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 /v1/chat/completions、/v1/responses、/v1/messages（Anthropic）等端点
- 从本机安装的 OpenCode CLI 自动捕获并刷新 harness 前言与工具清单
- 429/5xx 时自动回退到下一个可用免费模型，并支持模型别名
- 内置仪表盘与热重载配置 zen-proxy.json

## 适用场景

- 在 Claude Code 中加载 Zen 免费模型列表
- 给 Cline/Aider 等任意 baseURL 型 agent 接入免费模型
- 本地运行代理并按需配置回退与限流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Use OpenCode Zen's free models from any AI coding agent.
> L77: |`POST /v1/chat/completions`|OpenAI, streaming and not|
> L79: |`POST /v1/messages`|Anthropic Messages API — **this is the Claude Code one**|

## 星数曲线

```mermaid
xychart-beta
    title "12errh/zen-proxy 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 148 --> 174
    line [150, 151, 152, 155, 157, 159, 160, 162, 163, 165, 167, 166, 167, 168, 169, 170, 172, 171, 172, 172]
```

2026-12-04 150 → 2027-01-02 172（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5b6c5e1f97f2` · [字段定义](../../DATASET.md)*
