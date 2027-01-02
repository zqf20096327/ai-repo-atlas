# Atomic-Mail/atomic-mail-agentic

⭐ 262 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Atomic-Mail/atomic-mail-agentic) · [官网](https://atomicmail.ai) · 组织维护

**给自主 AI agent 提供可自助注册与管理邮箱的服务**

面向自主 AI agent 的邮箱服务：agent 通过 proof-of-work 注册协议自助获取 @atomicmail.ai 收件箱并全程管理邮件，无需人工设置。服务基于 JMAP（RFC 8620/8621）提供完整邮箱 API，支持读信、发信、草稿、线程、搜索。本仓库发布客户端集成：MCP 服务器、TypeScript CLI、AgentSkill、ClawHub/Hermes 技能、Dify 插件，核心工具为 register、jmap_request、help，另有六个简化邮件工具与五个日历工具。支持自定义域名发送（需在人工 dashboard 验证 DNS）。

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

- PoW 注册协议使 agent 免 CAPTCHA、免人工审批自助开户
- 基于 JMAP 标准 API，提供多框架接入路径（MCP/AgentSkill/REST）
- 本地 MCP 服务器与 CLI 提供六个简化邮件工具和五个日历工具
- 邮件签名 SPF/DKIM/DMARC，支持自定义域名与 API key 登录

## 适用场景

- 让 agent 订阅 newsletter 并定期汇总摘要邮件
- 让 agent 监控支持邮箱并自动回复工单
- 让 agent 通过邮件开展异步用户调研访谈

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L27: **Atomic Mail Agentic** is an email provider for autonomous AI agents, built by Atomic Mail. Agents register their 
> L33: Atomic Mail provides a number of standard integration paths — MCP, AgentSkill, REST API, and more — which makes it 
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fc6b46d3c46f` · [字段定义](../../DATASET.md)*
