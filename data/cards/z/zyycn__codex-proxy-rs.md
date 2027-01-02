# zyycn/codex-proxy-rs

⭐ 1,804 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**给个人/团队自托管的多账号 AI 模型接入网关**

基于 Rust 的自托管反向代理网关，将 OpenAI（Codex）、xAI（Grok）、Google Antigravity 的账号与 API Key 纳管为统一号池，对外透传 Responses / Messages / GenAI 原生接口并兼容 Chat Completions。内置按负载与健康度的账号调度、会话防关联与隐私脱敏、分组级模型授权、Key 级并发限流与预算配额，以及用量统计看板；支持插件扩展与 Linux/macOS/Windows 部署，依赖 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纳管 OpenAI（Codex）、xAI（Grok）、Google Antigravity 号池与 API Key
- 原生透传 Responses / Messages / GenAI，兼容 Chat Completions
- Key 级并发、限流、预算配额与用量自助看板
- 插件体系支持接入新平台与定制调度策略

## 适用场景

- 把多个官方账号聚合成统一入口分给多个客户端使用
- 给团队/自用 Key 做模型权限、限额与用量统计管理
- 在自托管环境接入多个模型平台并统一调度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L21: - **账号接入**　纳管 OpenAI（Codex）、xAI（Grok）、Google Antigravity 号池与 API Key
> L22: - **模型接口**　原生透传 Responses / Messages / GenAI，兼容 Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "zyycn/codex-proxy-rs 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1683 --> 1805
    line [1693, 1715, 1728, 1739, 1750, 1783, 1795, 1795]
```

2026-12-24 1,693 → 2027-01-02 1,795（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6f7a72af1cbb` · [字段定义](../../DATASET.md)*
