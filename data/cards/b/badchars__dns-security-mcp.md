# badchars/dns-security-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-09-18 · [GitHub](https://github.com/badchars/dns-security-mcp) · [官网](https://www.npmjs.com/package/dns-security-mcp) · 个人维护

**给 AI agent 提供 103 个 DNS 安全检测工具的 MCP 服务器**

通过 Model Context Protocol 向 AI agent 暴露 103 个工具（13 类），覆盖 DNSSEC 链验证、子域名接管检测、DNS 隧道分析、typosquatting 识别、SPF/DKIM/DMARC 邮件安全审计、证书透明度监控、黑名单与基础设施加固，输出 JSON/Markdown/SARIF 报告。核心功能 100% 本地运行，通过本地 DNS 查询完成，无需 API key（仅富化功能可选）。以 npm 包分发，TypeScript 编写，依赖 3 个，配置后由 Claude Code、Claude Desktop、Cursor 等 MCP 客户端调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 103 个工具、13 个类别（DNS 侦察/DNSSEC/邮件安全/劫持/隧道/CT/黑名单等）
- 核心功能 100% 本地 DNS 查询，无需 API key
- 支持 JSON、Markdown、SARIF 报告输出
- npx 免安装运行，仅 3 个依赖

## 适用场景

- 让 Claude/Cursor 等 agent 对域名做一站式 DNS 安全审计
- 检测企业域名的邮件伪造风险（SPF/DKIM/DMARC 配置核查）
- 排查子域名接管与 DNS 隧道等攻击面
- 监控域名证书签发与黑名单声誉

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29:  DNSSEC validation, subdomain takeover detection, DNS tunneling analysis, typosquatting, email security audit, cert
> L63: **dns-security-mcp** gives your AI agent 103 tools across 13 categories via the Model Context Protocol. The agent p
> L123: All 103 tools work immediately. No API keys required for core functionality &mdash; everything runs via local DNS 

## 星数曲线

```mermaid
xychart-beta
    title "badchars/dns-security-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b79b8d74fd9a` · [字段定义](../../DATASET.md)*
