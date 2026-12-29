# d4rken/clankermux

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/d4rken/clankermux) · 个人维护

**自托管编码代理网关：将付费模型账号统一到一个 API 后方**

一个面向编码代理工具的自托管 API 网关：用户把已付费的模型账号（OAuth 登录或 API key）接入网关，编码客户端改指向网关的两个端点；网关按优先级选择账号服务每个请求，在限流或临时失败时切换到其他账号，并按客户端限制可访问范围。提供会话粘性路由、模型别名与有序回退、配额池化与燃尽率预测、按账号/客户端筛选的统计分析。以 Bun/TypeScript 实现，需 Bun 1.4.4+，含仪表盘与首次启动设置码机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、OpenCode、Pi Agent、Oh My Pi 五种 harness，提供 Anthropic Messages 与 OpenAI Responses/Chat Completions 两个端点
- 账号优先级选择、跨账号故障转移与 429 重试
- 模型别名带有序回退目标，流式输出在回退时不重启
- 5 小时/7 天配额池化、燃尽率预测与按账号/客户端的统计面板

## 适用场景

- 把多个 Claude/OpenAI 账号聚合到一个入口，供多个编码客户端共用
- 在账号限流或故障时自动切换账号，避免中断代理任务
- 监控各客户端与账号的用量、延迟与缓存命中率
- 为团队限制每个客户端可访问的模型与账号范围

## 场景标签

`编码 Agent` `模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L1: ClankerMux: a self-hosted gateway for coding agents
> L8: A gateway that puts the model accounts you pay for behind one API. Your coding
> L15: * **Harnesses**: Claude Code, Codex, OpenCode, Pi Agent, Oh My Pi. Two

## 星数曲线

```mermaid
xychart-beta
    title "d4rken/clankermux 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-21", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ec0293d541b0` · [字段定义](../../DATASET.md)*
