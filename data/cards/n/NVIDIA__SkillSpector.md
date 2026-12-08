# NVIDIA/SkillSpector

⭐ 29,136 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**安装前扫描 AI agent 技能安全风险的检测工具**

面向 Claude Code、Codex CLI、Gemini CLI 等使用的 agent 技能包，在安装前进行安全检测：覆盖 71 种漏洞模式、17 个类别（提示注入、数据外泄、供应链、MCP 工具中毒等），输入支持 Git 仓库、URL、zip、目录或单文件。采用两阶段分析：静态分析加可选的 LLM 语义评估，输出 0-100 风险评分与终端/JSON/Markdown/SARIF 报告。以 Python 包分发，要求 Python 3.12/3.13 以获得预编译 YARA wheel，另提供 Docker 镜像；属于 NVIDIA Verified Skills 发布管线的组成部分。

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

- 71 种漏洞模式、17 类检测：提示注入、数据外泄、供应链、MCP 最小权限与工具中毒等
- 静态分析 + 可选 LLM 语义评估的两阶段扫描，风险评分 0-100
- 支持 OSV.dev 实时 CVE 查询、基线/误报抑制、递归与批量扫描
- 输出终端/JSON/Markdown/SARIF 多格式报告，支持 zh/ja/ko 多语言检测

## 适用场景

- 安装社区 agent 技能前检查是否存在恶意模式或提示注入
- CI 中对技能仓库做批量扫描并以 SARIF 报告集成门禁
- 审计 MCP 服务器的权限配置与工具投毒风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before inst
> L14: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 20452 --> 29757
    line [21227, 24898, 25438, 25677, 25877, 26030, 26199, 26446, 26639, 26805, 26947, 27059, 27166, 27290, 27440, 27670, 27801, 27945, 28062, 28192, 28346, 28537, 28671, 28790, 28876, 28982, 28982]
```

2026-11-07 21,227 → 2026-12-08 28,982（+7,755）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f90c1fdf90b8` · [字段定义](../../DATASET.md)*
