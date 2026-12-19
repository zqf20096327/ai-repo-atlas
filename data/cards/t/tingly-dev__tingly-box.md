# tingly-dev/tingly-box

⭐ 392 · Go · MPL-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tingly-dev/tingly-box) · [官网](https://tingly-dev.github.io/tingly-box/) · 组织维护 · 中文 README

**团队共享的 LLM 网关：统一接入任意 Agent 与模型**

用 Go 与 Node 构建的 AI 网关与工作台：以统一端点桥接多个模型提供方，协议双向转换，支持按成本、速度或自定义策略的路由；内置团队共享端点、成员独立密钥与按人用量统计，另提供 MCP 工具与配置、图像生成 API、经 Telegram/钉钉/飞书/企业微信等 IM 的远程控制，以及可视化 Web 管理界面。通过 npm、npx 或 Docker 分发，运行后监听 12580 端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一端点桥接任意 Agent 与模型，协议双向转换（Anthropic/OpenAI）
- 团队共享端点：成员独立密钥、数据隔离与按人用量追踪
- DeepSeek 专项适配：协议转换、缓存命中优化、视觉代理、1M 上下文
- 经 Telegram/DingTalk/Feishu/Lark/Weixin/WeCom 远程控制 Agent

## 适用场景

- 为个人或团队部署一个统一管理多模型密钥与路由的网关
- 让 Claude Code 等编码 Agent 在不同场景下切换模型
- 用统一的 OpenAI 兼容端点接入自托管推理服务器
- 通过 IM 机器人在手机上远程操控 Agent 任务

## 场景标签

`模型网关` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: Tingly Box **connects any agent to any model** — for you and your whole team, with built-in power-ups.
> L20:  * Unified endpoint for AI — bridge any providers, with protocols translated both ways
> L26:  * Shared team endpoint with centrally managed model rules

## 星数曲线

```mermaid
xychart-beta
    title "tingly-dev/tingly-box 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 381 --> 393
    line [382, 383, 384, 385, 389, 390, 391, 392, 392]
```

2026-11-20 382 → 2026-12-19 392（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `16903efad015` · [字段定义](../../DATASET.md)*
