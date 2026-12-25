# zyycn/codex-proxy-rs

⭐ 1,715 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**面向开发者的多账号 AI 网关与反向代理**

基于 Rust 的自托管 AI 网关与反向代理，服务 Codex CLI、Claude Code、Grok Build、Antigravity 等客户端。集中管理 OpenAI、xAI、Google 账号，按负载、剩余额度与健康状态调度多账号，支持轮询分配。提供模型接口协议转换（Responses/Messages/GenAI 与 Chat Completions 互转）、账号分组的模型访问控制、Client Key 并发与消费限额、用量趋势与额度查询。部署依赖 Docker Engine 与 Compose Plugin，提供安装脚本及 macOS/Windows 发行包。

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

- 多账号调度：按负载、剩余额度、健康状态选账号，可轮询
- 协议转换：Chat Completions 访问 Responses/Messages/GenAI 三类上游
- 访问控制：账号分组限定模型，Client Key 并发/频率/消费限额
- Client Key 级用量趋势、剩余额度与请求记录查询

## 适用场景

- 自托管管理多个 AI 平台账号并统一调度
- 为团队分发受限额和并发控制的 API Key
- 用 Chat Completions 接口访问多种协议上游

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L9: A self-hosted AI gateway for Codex CLI, Claude Code, Grok Build, and Antigravity.
> L22: - **多账号调度**　根据负载、剩余额度和健康状态选择可用账号，也可轮询分配请求

## 星数曲线

```mermaid
xychart-beta
    title "zyycn/codex-proxy-rs 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 1691 --> 1717
    line [1693, 1715]
```

2026-12-24 1,693 → 2026-12-25 1,715（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e907d4228072` · [字段定义](../../DATASET.md)*
