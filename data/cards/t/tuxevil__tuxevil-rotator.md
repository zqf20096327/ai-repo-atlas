# tuxevil/tuxevil-rotator

⭐ 89 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多供应商多账号 AI 代理轮换网关，供 agent 接入**

OpenAI 兼容的本地 API 网关（TypeScript/Node），把 Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen 等多账号凭据聚合为单一本地端点，提供多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。提供 dashboard 管理界面与 Docker 镜像，并附 agent 安装提示文档供非开发者让 AI agent 代为安装。README 明确警告使用该代理可能触发供应商 ToS 风险。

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

- OpenAI 兼容端点，覆盖 chat/completions、responses、messages、images 等路由
- 多账号负载均衡与按模型配额路由、账号健康评分
- Virtual Keys 访问控制与成本审计
- 提供 agent 可执行的安装提示文档（docs/agent-install-prompt.md）

## 适用场景

- 为多个免费额度 LLM 账号做配额聚合与轮换
- 给 Claude Code/Codex 等 agent 提供统一本地 API 端点
- 通过 dashboard 管理多账号配额与访问密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across p

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-16", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 86 --> 90
    line [87, 88, 89, 88, 89, 89]
```

2026-12-04 87 → 2027-01-02 89（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7c3829b863c5` · [字段定义](../../DATASET.md)*
