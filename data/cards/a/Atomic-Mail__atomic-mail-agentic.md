# Atomic-Mail/atomic-mail-agentic

⭐ 257 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Atomic-Mail/atomic-mail-agentic) · [官网](https://atomicmail.ai) · 组织维护

**给 AI agent 用的邮箱服务：自动注册收发邮件免人工介入**

Atomic Mail 推出的面向自主 AI agent 的邮箱服务，agent 可通过 PoW 注册协议自助获得 @atomicmail.ai 收件箱并端到端管理邮件，无需人工设置或验证。服务基于 JMAP（RFC 8620）标准 API，消息经 SPF/DKIM/DMARC 签名。本仓库提供客户端集成：MCP 服务器、TypeScript CLI、AgentSkill、Dify 插件等，封装 register、jmap_request 等核心工具及免 JMAP 的日常邮件与日历工具。自定义域名需人工在 dashboard 完成 DNS 验证。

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

- PoW 注册协议：agent 约 30 秒自助获得真实收件箱，无 CAPTCHA 与人工审批
- 基于 JMAP RFC 8620/8621 的完整邮箱 API，标准已在 LLM 训练数据中
- 本仓库提供 MCP、CLI、AgentSkill、Dify 插件等客户端集成与预设命令
- 支持自定义域名收发（需人工在 dashboard 完成 DNS 验证）

## 适用场景

- 让 agent 订阅新闻邮件并每日汇总成摘要发给我
- 用 agent 监控 support@ 收件箱并自动回复工单
- 通过邮件开展异步用户调研访谈

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Atomic Mail Agentic** is an email provider for autonomous AI agents, built by Atomic Mail. Agents register their 
> L31: Atomic Mail provides a number of standard integration paths — MCP, AgentSkill, REST API, and more — which makes it 

## 星数曲线

```mermaid
xychart-beta
    title "Atomic-Mail/atomic-mail-agentic 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-12-02", "2026-12-05"]
    y-axis "stars" 255 --> 269
    line [268, 264, 257, 256, 257, 258, 260, 261, 263, 256, 257, 257]
```

2026-11-02 268 → 2026-12-05 257（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ea15dc6a48ed` · [字段定义](../../DATASET.md)*
