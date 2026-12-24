# lufox-digital/typo3-extension-upgrade-skill

⭐ 14 · Shell · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lufox-digital/typo3-extension-upgrade-skill) · 组织维护

**面向扩展开发者的 TYPO3 扩展升级 Agent Skill**

以 Agent Skills 开放标准打包的程序性知识库，指导扩展开发者将 TYPO3 扩展（第三方或自研）升级到更新的 LTS 版本：覆盖 Extension Scanner 弃用/移除 API 诊断、Rector PHP 代码迁移、Fractor 非 PHP 文件迁移（FlexForms/TypoScript/YAML/Fluid）、PHPStan 静态分析与 PHPUnit 测试。记录 v7→v14 的升级路径（v13→v14 为监控中），不覆盖 TYPO3 核心升级与站点迁移。附带 45 项弃用扫描检查的测试脚本与 CI 校验流程，运行时依赖仅为 Bash 与 GNU grep。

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

- 按 Agent Skills 开放标准打包，兼容 Claude Code、Cursor、GitHub Copilot 等平台
- 覆盖 Rector/Fractor 自动化代码迁移与 Extension Scanner API 诊断工具链
- 记录 v7→v14 共 7 条升级路径（v13→v14 状态为 Monitoring）
- scan-deprecations.sh 含 45 项弃用 API 检查，附 Python 标准库测试

## 适用场景

- 把现有 TYPO3 扩展升级到 v13/v14 LTS
- 让扩展同时兼容 TYPO3 12 与 13
- 修复扩展中对已弃用 TYPO3 API 的调用

## 场景标签

 · 领域:开发者工具/PHP 框架升级

## 证据(README 行号)

> L9: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L17: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L21: This skill guides extension developers through upgrading TYPO3 extensions (third-party or custom) to newer TYPO3 LT

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/typo3-extension-upgrade-skill 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-18", "2026-12-24"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-05 13 → 2026-12-24 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3bd1ee0310ba` · [字段定义](../../DATASET.md)*
