# shinthink/blitzstrike

⭐ 581 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shinthink/blitzstrike) · [官网](https://github.com/shinthink/blitzstrike) · 个人维护

**给 AI agent 用的 MCP 渗透测试审计工具集**

以 MCP 服务器形式交付的三层安全审计方法论：BLITZ 枚举攻击面、EAGLE-EYE 做源码到 sink 的数据流追踪、STRIKE 对每个发现做带 marker 与阴性对照的在线验证后才报告。由 LLM agent（Claude Code、Cursor 等 MCP 客户端）驱动规划与路由，Blitz Strike 提供确定性工具、playbook 知识库与防护栏（SSRF-safe safeFetch、预算上限、审计日志哈希链）。附带 Web3 审计、CWE/CVE 情报、CVSS 计算与 markdown/JSON 报告生成，通过 npx/bunx 零安装分发。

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

- 三层方法论：BLITZ 攻击面枚举、EAGLE-EYE 污点/数据流追踪、STRIKE 在线验证
- run_engagement 单次调用完成 scope 门控→triage→富化→findings 全流程
- server-side 执行，适配任意 MCP 客户端并自动写入各客户端配置
- 内置 130+ 工具目录、317+ 工具手册、17 份渗透 playbook 知识库

## 适用场景

- 让 agent 对源码仓库或线上站点做结构化渗透测试审计
- 在报告前对扫描命中做 live 验证以排除误报
- 给 agent 查询工具手册、攻击链与 fuzz payload 知识库
- 对 MCP 服务器本身做只读安全审计

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: source analysis, and validation — delivered as a universal MCP server. It
> L30: Blitz Strike is a Model Context Protocol (MCP) server (TypeScript / Bun) that
> L33: Claude Code, Cursor, Hermes, OpenCode, Claude Desktop, Gemini, or any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "shinthink/blitzstrike 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 518 --> 582
    line [523, 560, 563, 564, 563, 564, 565, 569, 577, 577]
```

2026-12-04 523 → 2027-01-02 577（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `340c595272d3` · [字段定义](../../DATASET.md)*
