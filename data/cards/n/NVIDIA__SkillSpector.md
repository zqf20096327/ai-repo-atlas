# NVIDIA/SkillSpector

⭐ 31,372 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**面向开发者的 agent 技能安装前安全扫描器**

SkillSpector 是 NVIDIA 开源的 AI agent 技能安全扫描工具，在安装 Claude Code、Codex CLI、Gemini CLI 及 MCP 技能前检测漏洞与恶意模式。提供 71 个漏洞模式（17 类：提示注入、数据外泄、供应链、权限提升、MCP 工具投毒等），采用静态分析加可选 LLM 语义评估的两阶段流程，查询 OSV.dev 获取实时 CVE 数据，输出 0-100 风险评分与终端/JSON/Markdown/SARIF 报告。通过 uv/pipx 从 PyPI 安装，或用 Docker 镜像运行；Python 需 3.12–3.15，YARA 依赖在部分解释器上需源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 18,102 位贡献者
- 涨星:近 1 天 **+88**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 71 个漏洞模式覆盖 17 类风险，含 MCP 最小权限与工具投毒检测
- 静态分析无需模型凭证，LLM 语义评估可选（anthropic/openai 等配置）
- SC4 实时查询 OSV.dev 的 CVE 数据，支持本地快照与回退
- 基线/误报抑制机制，重扫只呈现新增问题

## 适用场景

- 安装第三方 agent 技能前检查是否存在提示注入或数据外泄风险
- 在企业流水线中设置技能安装门禁（gate installs）
- 审计自有 MCP 服务器的权限配置与工具定义
- 在 CI 中生成 SARIF 格式的安全扫描报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before inst
> L18: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 
> L38: - **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, su

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28254 --> 31655
    line [28537, 28671, 28790, 28876, 28982, 29136, 29324, 29431, 29511, 29587, 29650, 29758, 29821, 29954, 30002, 30059, 30118, 30256, 30343, 30456, 30539, 30630, 30749, 30842, 31246, 31372, 31372]
```

2026-12-03 28,537 → 2027-01-02 31,372（+2,835）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `225f6119a459` · [字段定义](../../DATASET.md)*
