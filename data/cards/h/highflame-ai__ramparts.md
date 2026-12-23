# highflame-ai/ramparts

⭐ 102 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/highflame-ai/ramparts) · [官网](https://www.highflame.com) · 组织维护

**扫描 MCP 服务器与 AI agent 技能文件的安全扫描器**

用 Rust 编写的命令行安全扫描器，覆盖 AI agent 信任的两个攻击面：网络上的 MCP 服务器与磁盘加载的技能文件。检测手段包括 52 条 YARA 静态规则、抗混淆重扫（零宽字符/同形字/编码解码）、LLM 语义分析、跨域分析、经 OSV.dev 的供应链 CVE 查询、内容指纹漂移检测，并将发现映射到 OWASP MCP Top 10 与 Agentic Skills Top 10。输出支持终端、JSON、SARIF 与 markdown。通过 cargo 安装，也可作为 REST 服务器或 stdio MCP 服务器运行。README 提示其仅做静态分析，需与运行时防护结合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器发现与审计：prompt injection、tool poisoning、密钥泄漏、路径穿越、CVE 等
- 52 条 YARA 规则 + 归一化/解码重扫的抗规避静态分析
- LLM 驱动的语义分析与 OSV.dev 供应链 CVE 查询
- 内容指纹基线检测配置/工具/技能的事后替换（rug-pull）

## 适用场景

- 接入第三方 MCP 服务器前先做安全审计
- CI/CD 中用 SARIF 对新增技能或 MCP 配置变更做门禁
- 发布 agentskills.io 技能包前验证 spec 合规与过度授权
- 为 AI agent 部署准备 OWASP 标签化的合规证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: **Ramparts** scans the two surfaces an AI agent trusts most: the **MCP servers** it talks to over the network, and 
> L50: - **MCP users** — scan third-party MCP servers before connecting; validate local servers before production
> L68: cargo install ramparts

## 星数曲线

```mermaid
xychart-beta
    title "highflame-ai/ramparts 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 98 --> 103
    line [99, 100, 101, 100, 101, 99, 100, 101, 102, 102]
```

2026-11-24 99 → 2026-12-23 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c89f2b387967` · [字段定义](../../DATASET.md)*
