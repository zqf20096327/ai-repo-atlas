# apache/casbin-gateway

⭐ 657 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/apache/casbin-gateway) · [官网](https://gateway.casbin.org) · 组织维护 · 中文 README

**统一监控本机 AI 编程 Agent 并聚合 44 家模型厂商的网关**

本地运行的 AI 编程 Agent 管理网关：汇总本机安装的 Claude Code、Codex、Cursor、Gemini CLI 等 30 余个 Agent 的运行状态、账号、用量与提示记录，从 Agent 自身 transcript 读取花费，对上游 API 提供方做 A–F 真实性分级，并经 Casbin 策略对每个 Agent 的工具、模型与提供方施加约四十项权限开关。支持故障时切换到其他厂商、多订阅配额池化、Agent 的安装/升级/回滚，以及 MCP 服务器、技能与指令文件在 Agent 间比对复制。单命令安装，数据存于本地 SQLite，无数据库/Go/Node 依赖，带桌面窗口与托盘，也可无界面运行于 localhost:17000。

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

- 对每个 API 提供方独立探测并给出 A–F 真实性分级
- 44 个厂商预设与任意 OpenAI/Anthropic 兼容 base URL，单端点接入
- 基于 Casbin 策略的每 Agent 权限控制与请求中继
- 从 Agent 自身 transcript 读取提示与花费，含未经网关的流量

## 适用场景

- 核查 API key 背后的服务是否与宣传一致（模型替换、伪造缓存命中）
- 统一管理本机多个编程 Agent 的提供方配置、权限与版本
- 某个提供方欠费或限流时自动切换到下一家继续工作
- 审计每个 Agent 发送的完整请求内容与开销

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L96: - **Is that API key what it was sold as?** A reseller can serve a cheaper model, fake a cache hit, or quietly drop 
> L98: - **One place for all of them.** Point Claude Code, Codex, Cursor, Gemini CLI and the rest at any of 44 model vendo
> L201: - **Say what each agent may do** — around forty switches per agent, in groups, over its tools, models and provider

## 星数曲线

```mermaid
xychart-beta
    title "apache/casbin-gateway 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 648 --> 658
    line [649, 650, 649, 650, 652, 653, 654, 655, 656, 657]
```

2026-11-13 649 → 2026-12-12 657（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `efdd4d63db98` · [字段定义](../../DATASET.md)*
