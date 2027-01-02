# runta-dev/clawshell

⭐ 355 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/runta-dev/clawshell) · [官网](https://clawshell.org) · 组织维护

**为 OpenClaw/Hermes Agent 提供密钥隔离与 PII 防护的本地代理**

运行于 OpenClaw/Hermes Agent 与上游 LLM API 之间的安全代理进程（Rust/Tokio 实现）：持有并替换真实 API 密钥，Agent 侧仅使用虚拟密钥；对请求与响应体做基于可配置正则的 DLP 扫描，支持 block/redact 动作；提供按发件人过滤的邮件读取端点、Codex/ChatGPT OAuth 设备码登录与令牌自动刷新、/admin/stats 运行统计。依赖 Unix 文件权限保护 /etc/clawshell 中的秘密，无 IdP/Vault 等外部依赖；内存占用低于 10MB。onboard 向导每次仅接入一个下游 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟→真实 API 密钥映射，真实密钥存储于仅 clawshell 系统用户可读的 /etc/clawshell
- 请求/响应体 DLP 扫描，自定义正则模式支持 block/redact 动作（SSE 流不扫描）
- Codex/ChatGPT OAuth 设备码流与自动令牌刷新，并做请求格式转换
- loopback 限定的 /admin/stats 运行统计，计数器每 30 秒落盘

## 适用场景

- 让本地 OpenClaw/Hermes Agent 不接触真实上游 API 密钥
- 阻止或脱敏出站请求中的 PII（SSN、信用卡号、邮箱等）
- 通过发件人白/黑名单限制 agent 可见的邮箱内容
- 用 ChatGPT/Codex 账号 OAuth 认证替代静态 API key

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: **ClawShell** is a security-privileged process for the **OpenClaw/Hermes Agent** ecosystem. It sits between OpenCla
> L62: - **Drop-in Sidecar**: The `clawshell onboard` wizard configures exactly one downstream LLM client per run — either
> L25: - **Multi-Provider Support**: Maps keys to OpenAI or Anthropic, injecting the correct authentication header format 

## 星数曲线

```mermaid
xychart-beta
    title "runta-dev/clawshell 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 351 --> 356
    line [352, 353, 354, 355, 355]
```

2026-12-04 352 → 2027-01-02 355（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `45a0f23d8fdc` · [字段定义](../../DATASET.md)*
