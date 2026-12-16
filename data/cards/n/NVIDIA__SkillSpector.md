# NVIDIA/SkillSpector

⭐ 29,821 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**安装前扫描 AI agent 技能的安全检测工具**

面向安装 agent 技能前的安全检查场景：读取 Git 仓库、URL、zip、目录或单文件，用 71 个模式（17 类）做静态分析，覆盖提示注入、数据外泄、供应链、MCP 权限与工具投毒等，可选 LLM 语义评估作第二阶段，输出 0-100 风险评分与终端/JSON/Markdown/SARIF 报告；SC4 联网查询 OSV.dev 获取 CVE。支持递归扫描技能集合并批量并行扫描，支持 zh/ja/ko 多语检测。属 NVIDIA Verified Skills 流水线的一部分。安装需 Python 3.12/3.13（较新解释器需本地编译 YARA），另提供 Docker 镜像。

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

- 71 个漏洞模式、17 个类别的静态分析，含 MCP 权限与工具投毒检测
- 两阶段分析：静态扫描 + 可选 LLM 语义评估
- 输出 0-100 风险评分及终端/JSON/Markdown/SARIF 报告
- SC4 实时查询 OSV.dev，支持基线误报抑制

## 适用场景

- 安装来自第三方的 Claude Code/Codex 技能前检查其安全性
- 在 CI 中对技能仓库做批量扫描并拦截不完整覆盖
- 审计 MCP 工具的权限配置与投毒风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: SkillSpector helps you answer: **"Is this skill safe to install?"**
> L14: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 
> L33: - **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, su

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 26115 --> 30089
    line [26446, 26639, 26805, 26947, 27059, 27166, 27290, 27440, 27670, 27801, 27945, 28062, 28192, 28346, 28537, 28671, 28790, 28876, 28982, 29136, 29324, 29431, 29511, 29587, 29650, 29758]
```

2026-11-17 26,446 → 2026-12-16 29,758（+3,312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3a322fe062a6` · [字段定义](../../DATASET.md)*
