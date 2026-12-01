# riba2534/hpc-mail

⭐ 42 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/riba2534/hpc-mail) · [官网](https://hpc.email) · 个人维护 · 中文 README

**给需要多域名接码的个人/团队：跑在 Cloudflare 上的无服务器邮箱系统**

基于 Cloudflare Workers + Email Routing + D1/KV/R2 的多域名多用户邮箱系统，无 SMTP 服务器与 VPS。核心机制：任意域名 catch-all 即收即用，用户认领地址后收发；验证码用正则同步提取、可选大模型兜底，邮件详情可一键翻译中文；提供 /v1 REST API 与 /skill.md Agent 操作指南，配 OpenAPI 3.1 描述。限制：外发到外部地址需 Workers Paid 计划，日常收件基本落在免费额度内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多域名 catch-all，任意前缀地址即收即用，验证码自动提取并经 API 返回 verificationCode 字段
- 站点提供 /skill.md Agent 操作说明与 OpenAPI 3.1 描述，AI Agent 拿账号即可收发邮件
- 转发到外部邮箱（含中转降级）、飞书卡片、通用 Webhook 通知，push 到 main 自动部署
- 开放 API 支持 Key scope、限流、IP 白名单与调用审计；账户支持 TOTP 两步验证

## 适用场景

- 注册网站时现编一个地址接收验证码
- 让 AI Agent 通过 API 自己收信、读验证码、回复邮件
- 用多个自有域名搭建统一管理的多用户邮箱
- 把收到的邮件转发/推送到常用通知渠道

## 场景标签

 · 领域:邮箱/自托管服务

## 证据(README 行号)

> L28: HPC Mail 是一个完全跑在 Cloudflare 上的邮箱系统。它用 **Email Routing（收件）+ Workers（处理）+ D1 / KV / R2（存储）** 组合出，可选接入一个 OpenAI 兼容大模型（
> L63: 这是 HPC Mail 与传统 webmail 最大的差异点：它把「让 AI 替你收发邮件」当成一等公民。
> L65: - **`/skill.md`** — 部署后站点根路径直接提供一份按 Agent Skill 标准写的 API 操作指南，AI 拿到用户名密码即可照着完成登录、认领地址、收信、读验证码、发信、回复全流程

## 星数曲线

```mermaid
xychart-beta
    title "riba2534/hpc-mail 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-01"]
    y-axis "stars" 30 --> 43
    line [33, 34, 35, 31, 36, 37, 38, 40, 41, 42, 42]
```

2026-10-29 33 → 2026-12-01 42（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `7cc0b05938e0` · [字段定义](../../DATASET.md)*
