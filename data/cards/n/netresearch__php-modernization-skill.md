# netresearch/php-modernization-skill

⭐ 71 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/netresearch/php-modernization-skill) · 组织维护

**给 AI 编码代理用的 PHP 8.x 现代化技能包**

遵循 Agent Skills 开放标准的技能包，为支持该标准的 AI 代理提供 PHP 7.x/8.0–8.3 升级到 8.4/8.5 的专家模式与流程知识。随包附带 Python 工具链（introspect 概况分析、verify_php_project 校验、modernize_loop 编排），输出 JSON/SARIF/JUnit 格式的机器可读报告，并内置五条绑定式拒绝守则（如禁对 Doctrine 实体加 readonly、Rector 须先 dry-run）。支持按项目原型（Symfony/TYPO3/monorepo/generic）分支执行，要求目标项目具备 PHPStan、Rector 等静态分析工具。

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

- 遵循 Agent Skills 开放标准，兼容 Claude Code、Cursor、GitHub Copilot 等代理
- 附带 Python 校验器/编排器/分析器，输出 JSON(schema_version 1.1.0)、SARIF 2.1.0、JUnit XML 报告
- 五条绑定式硬守则与 PHP 8.0–8.5 特性参考
- 项目原型检测（typo3-extension/symfony-app/monorepo-package/generic-composer）分支执行

## 适用场景

- 让 AI 代理按守则安全地把 PHP 项目升级到 8.4/8.5
- 为项目配置 PHPStan level 9+/Rector/PHPat 静态分析栈
- 以 dry-run 模式审查自动化重构 diff 后再应用
- 在 CI 中接入 SARIF 报告与 PR 失败摘要

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L16: Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills spec
> L20: - **Agent contract**: a Python verifier (`verify_php_project.py`), orchestrator (`modernize_loop.py`), and cheap pr

## 星数曲线

```mermaid
xychart-beta
    title "netresearch/php-modernization-skill 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 53 --> 72
    line [57, 54, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 71]
```

2026-10-31 57 → 2026-12-03 71（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c649b589436f` · [字段定义](../../DATASET.md)*
