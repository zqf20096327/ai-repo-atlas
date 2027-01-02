# zyycn/codex-proxy-rs

⭐ 1,795 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**自托管多账号 AI 反代网关：统一纳管号池与 API Key**

基于 Rust 的自托管 AI 网关与反向代理，管理 OpenAI（Codex）、xAI（Grok）、Google Antigravity 的号池与 API Key，按负载、余量与健康度调度账号并支持故障转移。提供模型级访问控制（Key 并发、限流、预算配额）、用量看板，透传 Responses / Messages / GenAI 接口并兼容 Chat Completions。部署依赖 Docker Engine 与 Compose 插件，支持 Linux amd64/arm64，另提供 macOS 与 Windows 安装途径。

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

- 多账号调度：按负载、余量与健康度选路，支持故障转移与轮询
- 访问控制：分组级模型授权，Key 级并发、限流与预算配额
- 原生透传 Responses / Messages / GenAI，兼容 Chat Completions
- Key 级用量看板，实时追踪用量趋势、余量与调用明细

## 适用场景

- 将多个官方账号与 API Key 汇总为统一接入点分发给团队
- 为不同用户组配置模型权限与配额预算
- 实时查看各 Key 的用量趋势与调用明细

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L21: - **账号接入**　纳管 OpenAI（Codex）、xAI（Grok）、Google Antigravity 号池与 API Key
> L23: - **账号调度**　按负载、余量与健康度智能选路，支持故障转移与轮询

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4d470d95754e` · [字段定义](../../DATASET.md)*
