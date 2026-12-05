# tuxevil/tuxevil-rotator

⭐ 87 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多提供商多账号 AI 代理轮换网关：统一端点做配额路由**

以 OpenAI 兼容单端点形式提供的本地 LLM 网关：对 Google Antigravity、Ollama Cloud、OpenAI Codex、OpenCode Zen 等免费额度提供商做多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。提供 Web 仪表盘（Playground 测试、请求历史、用量分析）、install-agent 自动配置本地或 SSH 远程的 agent，并附 docs/agent-install-prompt.md 供非开发者让 AI agent 代为安装。README 明确警告使用该代理可能触发提供商 ToS 风险包括封号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号轮换与按模型配额路由、健康评分、Virtual Keys 访问控制
- OpenAI 兼容单端点，兼容 Chat/Responses/Anthropic Messages 三种请求格式
- install-agent 可本地或经 SSH 自动配置 agent 接入
- 仪表盘含 Playground 测试、请求历史、成本审计与遥测

## 适用场景

- 把多个免费额度账号轮换接入我的 AI 编码 agent
- 不想手动安装，让 Claude Code 或 Codex 按提示文件帮我部署
- 集中审计各账号的 token 用量与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across f

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 78 --> 88
    line [80, 79, 81, 82, 83, 82, 84, 85, 86, 87, 87]
```

2026-11-02 80 → 2026-12-05 87（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `84fd664a896c` · [字段定义](../../DATASET.md)*
