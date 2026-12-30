# 0x0pointer/Agent-smith

⭐ 174 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/0x0pointer/Agent-smith) · [官网](https://discord.gg/Pg6gBbr2Vj) · 组织维护

**给授权渗透测试者的 AI hacking agent：自动执行侦察到报告的渗透流程**

面向授权安全测试者的开源渗透测试 agent 平台：内置 50+ 工具（nmap、nuclei、Kali、Metasploit）在 Docker 沙箱容器中运行，35+ 技能覆盖 Web、API、云、Active Directory、AI/LLM 红队等领域，按四步向导从侦察、利用到报告产出 Markdown/CSV/JSON/PDF 交付物。依赖 Docker Desktop、Poetry 和一个 LLM 客户端（Claude Code、Codex 或 OpenCode），可按扫描选择 Claude/GPT/Gemini 或本地 GPU 模型。README 强调仅限授权测试，真实交战须在隔离可丢弃 VM 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 渗透工具以 Docker 容器沙箱运行，扫描间网络隔离
- 35+ 技能可链式执行，含 OWASP LLM Top 10 红队技能
- 每条 finding 基于存储工件并通过审查门，附覆盖矩阵
- 支持并行扫描、可完全自主运行或人工介入

## 适用场景

- 对自有系统执行黑盒/白盒授权渗透测试
- 对 AI 端点做 LLM 红队测试
- 白盒代码审查结合线上验证
- 从扫描数据集蒸馏本地模型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **The pentest framework built for the tester who wants to think, not babysit.**
> L8: You bring the expertise. agent-smith brings 50+ tools, the methodology, and the execution — and the two of you close
> L47: - **35+ skills that chain themselves.** Web, API, business logic, AI/LLM red-teaming, cloud, Active Directory, netw

## 星数曲线

```mermaid
xychart-beta
    title "0x0pointer/Agent-smith 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 158 --> 175
    line [159, 160, 161, 162, 166, 167, 168, 169, 171, 172, 173, 174]
```

2026-12-01 159 → 2026-12-30 174（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `44d91f9df4b5` · [字段定义](../../DATASET.md)*
