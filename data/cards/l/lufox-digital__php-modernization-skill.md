# lufox-digital/php-modernization-skill

⭐ 73 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/lufox-digital/php-modernization-skill) · 组织维护

**面向开发者的 PHP 8.x 现代化 Agent Skill 及验证工具集**

一个遵循 Agent Skills 开放标准的技能包，为将 PHP 应用现代化到 PHP 8.x 提供流程知识与可执行工具：包含 Python 编写的校验器 verify_php_project.py、编排器 modernize_loop.py 与项目分析器 introspect.py，输出 JSON/SARIF/JUnit 格式的机器可读报告，检测项目原型（Symfony/TYPO3/monorepo/generic-composer）并内置五条强制拒绝规则（如不对 Doctrine 实体加 readonly、未 dry-run 不应用 Rector）。覆盖 PHP 8.0–8.5 特性、PHPStan/PHPat/Rector/PHP-CS-Fixer/Infection 静态分析栈与 PSR/PER-CS 规范，可在 Claude Code、Cursor 等兼容平台上加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含 Python 校验器/编排器/分析器三个可执行工具，输出 JSON/SARIF/JUnit 报告
- 内置五条强制拒绝的 guardrails（SKILL.md 声明）
- 按原型（symfony-app/typo3-extension 等）分支校验与编排
- 覆盖 PHP 8.0–8.5 特性参考与 PHPStan/PHPat/Rector 等工具要求

## 适用场景

- 把旧 PHP 7.x 项目升级到 PHP 8.x 并补全类型声明
- 在 agent 中执行 PHPStan level 9+ 与架构测试检查
- 让 agent 以 dry-run 方式安全地运行 Rector 重构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Expert patterns for modernizing PHP applications to PHP 8.x with type safety, PSR / PER-CS compliance, static-analys
> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L16: Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills spec

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/php-modernization-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 70 --> 74
    line [72, 71, 72, 73, 73]
```

2026-12-05 72 → 2026-12-26 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e0719363fcc0` · [字段定义](../../DATASET.md)*
