# lufox-digital/security-audit-skill

⭐ 87 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/security-audit-skill) · 组织维护

**面向 AI agent 的 PHP 安全审计技能包，供开发者做漏洞检测**

遵循 Agent Skills 开放标准的技能包，提供 OWASP Top 10、CWE Top 25 2025、CVSS v3.1/v4.0 等安全审计模式与检查清单，可对任意项目使用，并针对 PHP/TYPO3 提供 80+ 自动化检查点、41 份参考指南与 PreToolUse 警告钩子。支持 Claude Code、Cursor、GitHub Copilot 等兼容 agent 平台，可通过 marketplace、skills 目录、npx、Composer、npm 等多种方式安装。审计脚本依赖 bash 4+、GNU grep、uv 等系统工具。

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

- 覆盖 XXE、SQL 注入、XSS、CSRF、SSRF 等漏洞检测模式
- CVSS v3.1/v4.0 风险评分与风险矩阵评估
- PHP/TYPO3 深度扫描：80+ 检查点、41 份参考指南
- 附带 PreToolUse hooks 与 DevSecOps 检查清单（SAST、依赖扫描、SBOM）

## 适用场景

- 让 AI agent 对代码库做 OWASP 安全审计
- 按 CVSS v4.0 对漏洞进行评分与排序
- 为 PHP/TYPO3 项目检查注入类漏洞与安全配置
- 搭建 CI/CD 安全流水线时参考 DevSecOps 清单

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/security-audit-skill 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 56 --> 89
    line [58, 59, 60, 74, 78, 79, 81, 82, 83, 85, 87, 87]
```

2026-12-05 58 → 2027-01-01 87（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f34e9e6c07a2` · [字段定义](../../DATASET.md)*
