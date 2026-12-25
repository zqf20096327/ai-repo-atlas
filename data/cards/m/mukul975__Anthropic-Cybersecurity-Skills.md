# mukul975/Anthropic-Cybersecurity-Skills

⭐ 38,117 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) · [官网](https://mahipal.engineer/Anthropic-Cybersecurity-Skills/) · 个人维护

**为 AI agent 提供 818 个网络安全技能的知识库**

社区维护的 agentskills.io 标准技能库，含 818 个结构化网络安全技能（SKILL.md：YAML frontmatter + 分步 Markdown），覆盖 34 个安全域，并映射到 MITRE ATT&CK v19.1、NIST CSF 2.0、MITRE ATLAS、D3FEND、NIST AI RMF 与 MITRE F3 六个框架。技能采用渐进披露设计（frontmatter 约 30 token 扫描，完整加载 500–2000 token），供 Claude Code、Codex CLI 等兼容平台上的 agent 加载使用。声明为独立社区项目，与 Anthropic PBC 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 48.1 天,年发版 4,15 位贡献者
- 涨星:近 1 天 **+80**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:— · 协议:MCP

## 能力要点

- 818 个技能覆盖 34 个安全域，映射 6 个行业框架
- agentskills.io 标准：YAML frontmatter 支持亚秒级发现
- 渐进披露：每个技能约 30 token 扫描、500–2000 token 全量加载
- 支持 Claude Code、GitHub Copilot、Codex CLI、Cursor、Gemini CLI 等平台

## 适用场景

- 让 agent 按资深分析师流程执行内存取证、威胁狩猎等任务
- 构建覆盖云安全、红队、事件响应等领域的 agent 技能库
- 在授权渗透测试与安全研究中给 agent 提供结构化工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L33: This repo contains **818 structured cybersecurity skills** spanning **34 security domains**, each following the age
> L123: **Anthropic Cybersecurity Skills** is not a collection of scripts or checklists. It is an **AI-native knowledge ba
> L91: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "mukul975/Anthropic-Cybersecurity-Skills 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36624 --> 38252
    line [36759, 36821, 36865, 36892, 36932, 36989, 37038, 37099, 37154, 37190, 37230, 37275, 37343, 37400, 37437, 37487, 37525, 37592, 37631, 37665, 37730, 37780, 37862, 37950, 37997, 38056, 38117]
```

2026-11-26 36,759 → 2026-12-25 38,117（+1,358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6df27f09ebdd` · [字段定义](../../DATASET.md)*
