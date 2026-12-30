# Institut-du-Numerique-Responsable/green-claude

⭐ 97 · Shell · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/Institut-du-Numerique-Responsable/green-claude) · [官网](https://institut-du-numerique-responsable.github.io/green-claude/) · 组织维护

**给 Claude Code 加生态设计规则的技能与本地审计工具**

由法国 Institut du Numérique Responsable 开发的 Claude Code 插件/技能：包含 132 条通用规则、覆盖 24 种语言/框架的 137 条语言规则、13 条负责任使用实践与 30 条 token 节约规则，规则引用 RGESN 2024 与 GR491。Claude 编写代码时按规则引导，另附本地审计脚本（不调用模型做检测）、评分脚本与合规率报告脚本；可选 hooks 在提交或代码写入后运行审计。审计仅标记候选问题，不认证 RGESN 合规。Claude.ai 与 API 渠道可上传打包后的技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 132 条通用规则对齐 RGESN 2024 的 9 个家族，含'AI 托管'新类目
- 24 种语言/框架的语言规则按文件扩展名按需加载
- 本地审计与评分脚本不调用模型做检测，需 bash 与 jq
- 提供 pre-commit hook 与 GitHub Actions 工作流两个可选检查点

## 适用场景

- 让 Claude 写代码时默认遵循低碳/资源节约规则
- 对现有文件做生态设计审计并生成改进清单
- 在 CI 中对每次 PR 运行规则测试并统计密度指标

## 场景标签

 · 领域:开发工具/可持续软件

## 证据(README 行号)

> L14: **Green Claude** helps Claude Code write code that uses fewer resources, with eco-design rules and a local audit to
> L18: A project by the Institut du Numérique Responsable: **132 general rules, 137 rules for 24 languages and frameworks,

## 星数曲线

```mermaid
xychart-beta
    title "Institut-du-Numerique-Responsable/green-claude 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-30"]
    y-axis "stars" 89 --> 98
    line [90, 91, 92, 93, 94, 96, 97, 97]
```

2026-12-01 90 → 2026-12-30 97（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c5ea0cbc14a` · [字段定义](../../DATASET.md)*
