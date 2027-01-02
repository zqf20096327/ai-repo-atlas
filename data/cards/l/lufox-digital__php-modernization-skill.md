# lufox-digital/php-modernization-skill

⭐ 73 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/php-modernization-skill) · 组织维护

**PHP 8.x 现代化 Agent Skill：为 AI 代理提供类型安全改造模式与验证工具**

面向支持 Agent Skills 开放标准的 AI 代理（Claude Code、Cursor、GitHub Copilot 等）发布的 PHP 现代化技能包，覆盖 PHP 8.0–8.5 特性、PSR/PER-CS 规范、PHPStan/Rector/PHPat/PHP-CS-Fixer/Infection 静态分析栈，以及 DTO、backed enum 等类型安全模式。附带 agent contract：Python 编写的验证器、编排器与剖析脚本，输出 JSON（schema_version 1.1.0）、SARIF 2.1.0 或 JUnit XML 格式的机器可读报告，并内置五条强制拒绝规则与项目原型检测。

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

- agent contract：verify_php_project.py / modernize_loop.py / introspect.py 三个 Python 工具
- 输出 JSON、SARIF 2.1.0、JUnit XML 机器可读验证报告与 archetype 检测
- 五条绑定式 guardrails（如 Doctrine 实体禁用 readonly、Rector 须先 dry-run）
- 四种项目原型（symfony-app、typo3-extension 等）分支处理

## 适用场景

- 让 AI 代理把 PHP 7.x/8.0–8.3 项目升级到 8.4/8.5
- 为项目配置 PHPStan level 10 与 PHPat 架构测试
- 在 CI 中运行验证器并上传 SARIF 到 GitHub Code scanning
- 改造 HTTP client 为 PSR-18 合规

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L16: Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills spec
> L20: - **Agent contract**: a Python verifier (`verify_php_project.py`), orchestrator (`modernize_loop.py`), and cheap pr

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/php-modernization-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-18", "2026-12-24", "2027-01-02"]
    y-axis "stars" 70 --> 74
    line [72, 71, 72, 73, 73]
```

2026-12-05 72 → 2027-01-02 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `786299a49b89` · [字段定义](../../DATASET.md)*
