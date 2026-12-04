# netresearch/security-audit-skill

⭐ 58 · Shell · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/netresearch/security-audit-skill) · 组织维护

**给 AI 编程代理用的 PHP 安全审计技能包**

按 Agent Skills 开放标准打包的安全审计知识库，覆盖 OWASP Top 10、CWE Top 25 2025、CVSS v3.1/v4.0 评分与 GitHub 项目安全检查，对任意项目可用；针对 PHP/TYPO3 提供 80+ 自动检查点、41 份参考指南与 PreToolUse 警告钩子。支持 Claude Code、Cursor、GitHub Copilot 等兼容代理，通过 marketplace、skills 目录、npx、Composer/npm 等多种途径安装；审计脚本依赖 bash 4+、GNU grep 与 uv，gh CLI 用于 GitHub 安全检查。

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
- CVSS v3.1/v4.0 风险评分与 OWASP ASVS 合规清单
- PreToolUse 钩子在命令执行前发出风险警告
- 支持 marketplace、git clone、npx、Composer、npm 多种安装方式

## 适用场景

- 让 Claude Code 对 PHP 项目做 OWASP 漏洞审计
- 按 CVSS v4.0 给发现的漏洞打分排序
- 搭建 CI/CD 安全流水线与依赖扫描

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L3: Security audit patterns (OWASP Top 10, CWE Top 25 2025, CVSS v4.0) and GitHub project security checks for **any proj

## 星数曲线

```mermaid
xychart-beta
    title "netresearch/security-audit-skill 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 47 --> 59
    line [51, 52, 48, 52, 53, 54, 55, 56, 58, 58]
```

2026-11-01 51 → 2026-12-04 58（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9a717d3da06b` · [字段定义](../../DATASET.md)*
