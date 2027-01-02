# lufox-digital/typo3-extension-upgrade-skill

⭐ 14 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/typo3-extension-upgrade-skill) · 组织维护

**为 Claude Code 等 agent 提供 TYPO3 扩展升级到新 LTS 的操作技能包**

遵循 Anthropic 开放的 Agent Skills 规范的技能包，引导扩展开发者将 TYPO3 扩展（第三方或自研）升级到更新的 LTS 版本：内置 Extension Scanner 弃用 API 诊断流程、Rector/Fractor 自动迁移、PHPStan 静态分析与 PHPUnit 测试设置，并记录 v7→v8 至 v13→v14 的升级路径。范围限定于扩展代码升级，不覆盖 TYPO3 项目安装、核心升级或站点迁移。提供 marketplace、skills 目录、npx、release 包、git clone、composer 多种安装方式，随附 45 项弃用扫描检查的行为测试。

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

- 覆盖 v7→v14 的扩展升级路径文档（v13→v14 为监控状态）
- 整合 Extension Scanner、Rector、Fractor、PHPStan、PHPUnit 工具链
- scan-deprecations.sh 提供 45 项弃用 API 检查
- 支持 Claude Code、Cursor、GitHub Copilot 等 skills 兼容平台

## 适用场景

- 把第三方或自研 TYPO3 扩展升级到 TYPO3 v13
- 让扩展同时兼容 TYPO3 12 和 13
- 修复扩展中对已弃用 TYPO3 API 的调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L17: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L21: This skill guides extension developers through upgrading TYPO3 extensions (third-party or custom) to newer TYPO3 LT

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/typo3-extension-upgrade-skill 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-18", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-05 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eeb90873bb0f` · [字段定义](../../DATASET.md)*
