# zyycn/codex-proxy-rs

⭐ 1,783 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**自托管多账号 AI 网关：为 Codex/Claude Code 等客户端做代理调度**

基于 Rust 的自托管 AI 网关与反向代理，集中管理 OpenAI（Codex）、xAI（Grok）、Google Antigravity 账号；按负载、剩余额度与健康状态做多账号调度，支持轮询分配。协议层转发 OpenAI Responses、Anthropic Messages、Google GenAI（Gemini）请求，并可将三类上游通过 Chat Completions 接口访问并转换请求/响应。提供账号分组访问控制、Client Key 并发/频率/消费限额与用量查询。要求 Linux amd64/arm64 主机装有 Docker Engine 与 Compose 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号调度：按负载、剩余额度、健康状态选号或轮询
- 协议转换：三类上游可经 OpenAI Chat Completions 接口访问
- Client Key 级并发上限、每分钟请求数与消费限额
- Client Key 登录查看用量趋势、剩余额度与请求记录

## 适用场景

- 自托管网关集中管理多个 Codex/Grok/Antigravity 账号
- 为团队客户端统一分配带限额与分组的访问密钥
- 查看各密钥的用量趋势与请求记录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L20: - **账号接入**　集中管理 OpenAI（Codex）、xAI（Grok）和 Google Antigravity 账号。通过 API Key 接入时，可用协议取决于所选平台
> L22: - **多账号调度**　根据负载、剩余额度和健康状态选择可用账号，也可轮询分配请求

## 星数曲线

```mermaid
xychart-beta
    title "zyycn/codex-proxy-rs 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1684 --> 1792
    line [1693, 1715, 1728, 1739, 1750, 1783]
```

2026-12-24 1,693 → 2026-12-31 1,783（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1c4596183e6b` · [字段定义](../../DATASET.md)*
