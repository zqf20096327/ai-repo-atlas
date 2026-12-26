# zyycn/codex-proxy-rs

⭐ 1,728 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**面向 AI CLI 开发者的多账号自托管代理网关**

基于 Rust 的自托管 AI 网关与反向代理，集中管理 OpenAI（Codex）、xAI（Grok）与 Google Antigravity 账号，按负载、剩余额度和健康状态做多账号调度，支持轮询分配。可转换 OpenAI Responses、Anthropic Messages 与 Google GenAI（Gemini）三类协议请求，并通过 Chat Completions 接口访问上游。提供按账号分组的访问控制、Client Key 并发/频率/消费限额与用量查询面板。要求 Linux amd64/arm64 主机安装 Docker Engine 与 Docker Compose 后运行安装脚本。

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

- 多账号调度：按负载、剩余额度和健康状态选择账号，支持轮询
- 协议转换：OpenAI/Anthropic/Google GenAI 请求发往相同协议上游，Chat Completions 可访问三类上游
- 访问控制：账号分组限定模型与功能，Client Key 设并发、频率与消费限额
- 用量查询：按密钥查看用量趋势、剩余额度与请求记录

## 适用场景

- 为团队自托管统一网关，接入多个上游 AI 账号
- 通过 Client Key 限额管理多用户的模型调用
- 在协议不同的客户端与上游之间做请求转换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L21: - **模型接口**　OpenAI Responses、Anthropic Messages 和 Google GenAI（Gemini）请求发往使用相同协议的上游。也可通过 OpenAI API 的 Chat Completio
> L23: - **访问控制**　通过账号分组限定可用模型和功能，为每个 Client Key 设置并发上限、每分钟请求数和消费限额

## 星数曲线

```mermaid
xychart-beta
    title "zyycn/codex-proxy-rs 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1690 --> 1731
    line [1693, 1715, 1728]
```

2026-12-24 1,693 → 2026-12-26 1,728（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1b1516f75307` · [字段定义](../../DATASET.md)*
