# NVIDIA/SkillSpector

⭐ 28,192 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**安装前扫描 AI agent 技能的安全检测器**

SkillSpector 是面向 AI agent 技能（SKILL.md、MCP 等）的安全扫描器，在安装前检测漏洞、恶意模式、提示注入、数据外泄与供应链风险。提供 71 种漏洞模式、两阶段分析（静态分析+可选 LLM 语义评估）、OSV.dev 实时 CVE 查询、0-100 风险评分与 SARIF/JSON/Markdown 报告。支持 Git/URL/zip/目录输入与递归批量扫描，属 NVIDIA Verified Skills 发布管线的一部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 18,102 位贡献者
- 涨星:近 1 天 **+88**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 71 种漏洞模式覆盖 17 类风险（提示注入、数据外泄、MCP 工具投毒等）
- 静态分析+可选 LLM 语义评估的两阶段扫描
- 对接 OSV.dev 实时查询依赖 CVE，支持本地快照回退
- 输出 Terminal/JSON/Markdown/SARIF 四种报告与 0-100 风险评分

## 适用场景

- 安装 Claude Code/Codex/MCP 技能前先做安全扫描
- CI 中批量扫描技能集合并对覆盖不全的扫描失败退出
- 用基线规则压制已知告警，重扫时只暴露新问题

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before inst
> L14: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 
> L33: - **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, su

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 20531 --> 28888
    line [22704, 23038, 23332, 23513, 23672, 23832, 21227, 24898, 25438, 25677, 25877, 26030, 26199, 26446, 26639, 26805, 26947, 27059, 27166, 27290, 27440, 27670, 27801, 27945, 28062, 28192, 28192]
```

2026-10-28 22,704 → 2026-12-01 28,192（+5,488）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `232f7b5b3b3a` · [字段定义](../../DATASET.md)*
