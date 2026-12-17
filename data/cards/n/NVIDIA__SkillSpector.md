# NVIDIA/SkillSpector

⭐ 29,954 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**安装前扫描 AI agent 技能安全风险的命令行检测工具**

面向 Claude Code、Codex CLI、Gemini CLI 等 agent 技能的静态安全扫描器：支持 Git 仓库、URL、zip、目录与单文件输入，内置 17 类共 71 个漏洞模式（提示注入、数据外泄、供应链、MCP 最小权限等），采用静态分析加可选 LLM 语义评估的两阶段流程，输出 0-100 风险评分与终端/JSON/Markdown/SARIF 报告。依赖 OSV.dev 做实时 CVE 查询，可设基线抑制已知发现。安装需 Python 3.12/3.13，部分平台 YARA 需源码编译；另有 Docker 镜像与 Pi/OpenCode 扩展。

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
- 静态分析可无模型凭证运行（--no-llm），LLM 语义评估可选
- SC4 实时查询 OSV.dev CVE 数据，支持离线快照与回退
- 输出终端/JSON/Markdown/SARIF 多格式报告与 0-100 风险评分

## 适用场景

- 安装第三方 agent 技能前检查是否含恶意模式或提示注入
- 企业内为技能发布设置安全门禁与基线复扫
- 审计 MCP 服务器配置的最小权限与工具投毒风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before inst
> L10: AI agent skills (used by Claude Code, Codex CLI, Gemini CLI, etc.) execute with implicit trust and minimal vetting.
> L14: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 26321 --> 30139
    line [26639, 26805, 26947, 27059, 27166, 27290, 27440, 27670, 27801, 27945, 28062, 28192, 28346, 28537, 28671, 28790, 28876, 28982, 29136, 29324, 29431, 29511, 29587, 29650, 29758, 29821]
```

2026-11-18 26,639 → 2026-12-17 29,821（+3,182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a28656281899` · [字段定义](../../DATASET.md)*
