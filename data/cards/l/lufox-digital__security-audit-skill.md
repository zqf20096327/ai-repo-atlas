# lufox-digital/security-audit-skill

⭐ 87 · Shell · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/lufox-digital/security-audit-skill) · 组织维护

**给 AI agent 用的安全审计技能包：PHP/通用项目漏洞检查**

遵循 Agent Skills 开放标准的技能包，向兼容 agent 提供安全审计的程序性知识：覆盖 OWASP Top 10、CWE Top 25 2025、CVSS v3.1/v4.0 评分方法，通用项目检查与 PHP/TYPO3 深度扫描（80+ 检查点、41 份参考指南），并带 PreToolUse hook 警告与审计脚本（依赖 bash 4+、GNU grep、find、gh、uv）。安装途径包括 marketplace、skills 目录 git clone、npx skills、Composer/npm 等多种方式；npx 方式不安装 hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80+ 自动化 PHP/TYPO3 安全检查点与 41 份参考指南
- OWASP/CWE/CVSS v3.1 与 v4.0 风险评分方法与优先级框架
- PreToolUse hook 对危险命令的警告及配套测试脚本
- 支持 Claude Code、Cursor、GitHub Copilot 等 skills 兼容 agent

## 适用场景

- 让 Claude Code 等代理审计 PHP 项目的注入与 XSS 漏洞
- 按 CVSS v4.0 对发现的漏洞做风险评分与优先级排序
- 搭建 CI/CD 安全流水线与依赖/供应链扫描
- 对代码做 OWASP Top 10 合规检查清单核对

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/security-audit-skill 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 56 --> 89
    line [58, 59, 60, 74, 78, 79, 81, 82, 83, 85, 87, 87]
```

2026-12-05 58 → 2026-12-25 87（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2ac001fea77e` · [字段定义](../../DATASET.md)*
