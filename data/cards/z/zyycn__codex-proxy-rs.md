# zyycn/codex-proxy-rs

⭐ 1,750 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/zyycn/codex-proxy-rs) · [官网](https://codex-proxy-rs.ainz.cc) · 个人维护 · 中文 README

**给多账号 Codex/Claude Code/Grok/Antigravity 用户的自托管代理网关**

用 Rust 编写的自托管 AI 网关与反向代理：集中管理 OpenAI（Codex）、xAI（Grok）、Google Antigravity 账号，支持多账号调度（按负载、剩余额度与健康状态或轮询）、账号分组访问控制、Client Key 并发/频次/消费限额与用量统计。协议层支持 OpenAI Responses、Anthropic Messages、Google GenAI 三类上游协议及 Chat Completions 协议转换。提供 Linux 一键安装脚本、GHCR 镜像、macOS/Windows 发行包，管理端含登录预览。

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

- 多账号调度：按负载、剩余额度和健康状态选择，支持轮询
- OpenAI/Anthropic/Google 三类协议接入与 Chat Completions 协议转换
- Client Key 级访问控制：并发上限、每分钟请求数、消费限额
- 用量查询：密钥级用量趋势、剩余额度与请求记录

## 适用场景

- 自托管管理多个上游 AI 账号并统一调度
- 为团队 API Key 设置并发与消费限额
- 通过 Chat Completions 接口统一访问三类上游协议

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 基于 Rust 的自托管 AI 网关与反向代理，支持多账号调度、模型权限管理和用量统计
> L9: A self-hosted AI gateway for Codex CLI, Claude Code, Grok Build, and Antigravity.
> L20: - **账号接入**　集中管理 OpenAI（Codex）、xAI（Grok）和 Google Antigravity 账号。通过 API Key 接入时，可用协议取决于所选平台

## 星数曲线

```mermaid
xychart-beta
    title "zyycn/codex-proxy-rs 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1688 --> 1755
    line [1693, 1715, 1728, 1739, 1750, 1750]
```

2026-12-24 1,693 → 2026-12-29 1,750（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ef3cc5e146aa` · [字段定义](../../DATASET.md)*
