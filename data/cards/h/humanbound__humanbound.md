# humanbound/humanbound

⭐ 331 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/humanbound/humanbound) · [官网](https://docs.humanbound.ai/) · 组织维护

**AI agent 的对抗性安全测试引擎、SDK 与 CLI**

Humanbound 对 AI agent 做多轮对话式安全测试：向真实端点发起提示注入、越狱、工具滥用与数据泄露类攻击，由 AI judge 按安全策略给每条回复打分，产出 0–100 安全分（A–F 等级）与失败会话清单，发现项映射到 OWASP LLM/Agentic AI Top 10，并可导出为 humanbound-firewall 的防护规则。提供 CLI、Python SDK、GitHub Action 与 MCP server；可本地运行（无需登录），也可接入 Humanbound Platform 获得持续监控与托管攻击模型。企业版提供本地部署、SSO 与 SIEM 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮对话攻击（提示注入/越狱/工具滥用/数据泄露）与 AI judge 逐条评分
- 0–100 安全分与 A–F 等级，发现项映射 OWASP LLM 与 Agentic AI Top 10
- 失败发现可导出为 humanbound-firewall 防护规则并复测
- 提供 CLI、Python SDK、GitHub Action 与 MCP server 四种接入方式

## 适用场景

- 上线前对 agent 做红队测试
- 在每次 PR 中检测提示、工具或模型变更是否引入安全漏洞
- 将测试失败转化为防火墙规则做运行时拦截
- 通过 MCP 从编码 agent 查询测试结果或让 agent 代跑测试

## 场景标签

`网络安全` `多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Find vulnerabilities in your AI agents before attackers do.
> L37: - **Fits your workflow** — CLI, Python SDK, GitHub Action and an MCP server for coding agents
> L48: - **In production** — monitor the agent continuously and catch regressions (Platform)

## 星数曲线

```mermaid
xychart-beta
    title "humanbound/humanbound 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 251 --> 338
    line [258, 259, 268, 278, 280, 279, 281, 291, 294, 296, 297, 302, 311, 310, 315, 317, 318, 320, 324, 331, 331]
```

2026-11-27 258 → 2026-12-26 331（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5b52c8b1c3a3` · [字段定义](../../DATASET.md)*
