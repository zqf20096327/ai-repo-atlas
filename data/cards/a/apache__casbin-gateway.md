# apache/casbin-gateway

⭐ 654 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/apache/casbin-gateway) · [官网](https://gateway.casbin.org) · 组织维护 · 中文 README

**本地代理网关：统一监控与管理 AI 编码代理的模型接入**

面向个人机器的 AI 编码代理管理网关：将本机的 Claude Code、Codex、Cursor、Gemini CLI 等编码代理指向统一的 44 家模型厂商端点，提供 A–F 等级的 API 真实性探测、按代理的权限策略（编译为 Casbin 规则并逐请求执行）、用量与提示词记录（从代理自身转录读取，含未经过网关的流量），以及代理自身的安装/升级/回滚与 MCP、技能、提示词的跨代理复制。单命令安装，无数据库依赖，数据存于本地 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 家模型厂商预设端点与故障切换、模型路由规则
- A–F 分级的 API 真实性探测，可单端点探测无需安装
- 按代理约 40 项工具/模型/厂商开关，Casbin 策略逐请求执行
- 从代理自身转录读取用量与提示记录，含未走代理的流量；Windows 可见代理进程上传行为

## 适用场景

- 核验转售商提供的 API key 背后是否为宣传的模型
- 多家编码代理统一管理 API key、订阅配额与权限
- 某厂商配额用尽或宕机时自动切换到下一供应商
- 审计本机各编码代理发送的提示词与工具调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L2:  See what every AI coding agent on your machine is doing, and whether the API behind it is the one you paid for.
> L96: - **Is that API key what it was sold as?** A reseller can serve a cheaper model, fake a cache hit, or quietly drop 
> L201: - **Say what each agent may do** — around forty switches per agent, in groups, over its tools, models and provider

## 星数曲线

```mermaid
xychart-beta
    title "apache/casbin-gateway 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07"]
    y-axis "stars" 642 --> 655
    line [643, 648, 649, 650, 649, 650, 652, 653, 654, 654]
```

2026-11-07 643 → 2026-12-07 654（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d600ceef06af` · [字段定义](../../DATASET.md)*
