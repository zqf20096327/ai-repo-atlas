# tuxevil/tuxevil-rotator

⭐ 87 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**面向非技术用户的多供应商多账号 LLM 本地代理网关**

OpenAI 兼容的本地网关，将 Google Antigravity、Ollama Cloud、OpenAI Codex、OpenCode Zen 等免费额度供应商的多账号凭证统一到单一本地端点，提供多账号负载均衡、按模型配额路由、账号健康评分、Virtual Key 访问控制与成本审计。非技术用户可让 AI agent 依照 docs/agent-install-prompt.md 完成安装、登录、后台服务与接线。README 明确警告多账号轮换可能触发供应商条款执行、导致账号受限或封禁。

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

- 多账号负载均衡与按模型配额路由，单账号亦可使用
- OpenAI/Anthropic Messages 兼容路由，支持 Gemini 图像输出与音频转录
- Virtual Key 访问控制、请求历史与成本审计仪表盘
- 提供 agent 自动安装提示文档与旧镜像迁移指南

## 适用场景

- 聚合多个免费额度账号供本地编码 agent 调用
- 按配额与账号健康自动切换模型与账号
- 通过仪表盘审计 token 用量与成本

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `59b366af296f` · [字段定义](../../DATASET.md)*
