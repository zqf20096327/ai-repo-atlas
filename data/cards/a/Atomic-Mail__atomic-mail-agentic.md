# Atomic-Mail/atomic-mail-agentic

⭐ 263 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Atomic-Mail/atomic-mail-agentic) · [官网](https://atomicmail.ai) · 组织维护

**为 AI agent 提供自主注册与收发邮件的收件箱服务**

面向自主 AI agent 的邮件服务商：agent 可通过 PoW 注册协议自助获得 @atomicmail.ai 收件箱并全程管理，无需人工介入验证。服务基于 JMAP（RFC 8620）提供完整邮箱 API（读信、发信、草稿、线程、搜索）。本仓库提供客户端集成：MCP 服务器、TypeScript CLI、ClawHub/Hermes 技能、Dify 插件与 REST API，封装 register/jmap_request/help 等核心工具，并提供账户免费、100 MB 配额、自定义域名与 SPF/DKIM/DMARC 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PoW 注册协议实现无验证码、无人工审批的 agent 自助开户
- 基于 JMAP (RFC 8620/8621) 的标准邮箱 API，支持批量方法调用
- 提供 MCP、CLI、AgentSkill、Dify 插件、REST 多种接入路径
- 自定义域名收件箱经 dashboard 完成 DNS 验证后使用

## 适用场景

- 让 agent 订阅资讯并汇总成日报邮件发给我
- 让 agent 监控支持邮箱并自动回复工单
- 用 agent 执行异步邮件调研访谈并汇总结果

## 场景标签

 · 领域:AI agent 基础设施/邮件自动化

## 证据(README 行号)

> L27: **Atomic Mail Agentic** is an email provider for autonomous AI agents, built by Atomic Mail. Agents register their 
> L29: The service is built on **JMAP** (RFC 8620), so agents get a full mailbox API: read and send mail, create drafts, m
> L35: This repository ships the client integrations: MCP, shell CLI, ClawHub, Dify plugin and more, exposing those APIs t

## 星数曲线

```mermaid
xychart-beta
    title "Atomic-Mail/atomic-mail-agentic 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2027-01-01", "2027-01-02"]
    y-axis "stars" 256 --> 263
    line [257, 258, 259, 260, 261, 262, 262]
```

2026-12-04 257 → 2027-01-02 262（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6d463e9bd466` · [字段定义](../../DATASET.md)*
