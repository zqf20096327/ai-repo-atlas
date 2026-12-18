# shinthink/blitzstrike

⭐ 564 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/shinthink/blitzstrike) · [官网](https://github.com/shinthink/blitzstrike) · 个人维护

**面向 MCP agent 的渗透测试方法论工具带：侦察-分析-验证三阶段审计**

以 MCP server（TypeScript/Bun）形式交付的三层安全审计方法论：BLITZ 枚举攻击面，EAGLE-EYE 做 source-to-sink 数据流追踪与污点分析，STRIKE 对每个发现做带标记反射与阴性对照的在线验证后才输出。LLM 负责规划与路由，本工具提供确定性执行与护栏（scope 强制、预算上限、SSRF-safe 出站请求、审计日志哈希链）。附带 Web3 审计、CWE/CVE 情报、317+ 工具手册、17 本实战 playbook 与报告生成。通过 npx/bunx 零安装运行，install 命令自动写入检测到的 MCP 客户端配置。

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

- 三层审计流水线（BLITZ/EAGLE-EYE/STRIKE），发现须经在线验证后报告
- run_engagement 单调用完成全流程审计，自动附加漏洞利用工具手册
- 130 个安全工具目录与 317+ 深度手册、17 本实战 playbook 知识库
- SSRF-safe 出站请求、预算限制、动作日志与防篡改审计链

## 适用场景

- 让 Claude Code/Cursor 等 agent 对源码目录或在线站点执行结构化渗透测试
- 渗透测试中过滤模式匹配误报，仅报告经在线验证的发现
- 对 MCP server 自身做只读安全审计
- 按 CVSS v3.1 生成带 SHA-256 哈希的可复现审计报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: Blitz Strike is a Model Context Protocol (MCP) server (TypeScript / Bun) that
> L58: Blitz Strike is driven by the LLM — Claude, Hermes, OpenCode, Codex, or any
> L33: Claude Code, Cursor, Hermes, OpenCode, Claude Desktop, Gemini, or any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "shinthink/blitzstrike 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 516 --> 568
    line [520, 522, 523, 560, 563, 564, 563, 563]
```

2026-11-19 520 → 2026-12-18 563（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5960d037f048` · [字段定义](../../DATASET.md)*
