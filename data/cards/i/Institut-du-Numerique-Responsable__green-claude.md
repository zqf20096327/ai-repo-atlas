# Institut-du-Numerique-Responsable/green-claude

⭐ 90 · Shell · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Institut-du-Numerique-Responsable/green-claude) · [官网](https://institut-du-numerique-responsable.github.io/green-claude/) · 组织维护

**为 Claude Code 提供绿色编码规则与本地生态审计的技能**

Institut du Numérique Responsable 出品的 Claude Code 技能/插件：以 RGESN 2024、GR491、Green Software Foundation 与 W3C Web Sustainability Guidelines 为依据，内置 107 条通用规则、24 种语言/框架的 137 条语言规则、13 条负责任使用实践和 30 条 token 节制规则。Claude 写代码时加载规则进行引导，另附本地审计脚本（不调用模型做检测）、eco-score 密度评分、可选 pre-commit 钩子与 GitHub Actions 工作流。安装途径为插件市场、install.sh，或打包后上传 Claude.ai/Claude API。README 声明规则引导不保证每条回复生效，审计不构成 RGESN 合规认证，分数不等于能耗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 107 条通用规则覆盖 RGESN 2024 的 9 个家族及新增 Hosting for AI 类别
- 24 种语言/框架的 137 条语言规则，审计按文件扩展名按需加载
- 本地模式检测的 eco-audit.sh 审计与 eco-score.sh 密度评分（不含能耗计量）
- 可选 pre-commit 钩子、CI 工作流，以及面向 AI 会话的 13 条资源节制实践

## 适用场景

- 让 Claude Code 在写代码时默认应用生态设计规则
- 对现有文件做生态设计审计并列出可疑模式
- 在 PR 流程中跟踪仓库的规则密度变化
- 控制 AI 编码会话的 token 与算力消耗

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: **Green Claude** helps Claude Code write code that uses fewer resources, with eco-design rules and a local audit to
> L16: A project by the Institut du Numérique Responsable: **107 general rules, 137 rules for 24 languages and frameworks,
> L18: The skill guides the model when loaded; its application is not guaranteed on every response. The audit flags candid

## 星数曲线

```mermaid
xychart-beta
    title "Institut-du-Numerique-Responsable/green-claude 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-28"]
    y-axis "stars" 76 --> 91
    line [77, 83, 84, 85, 77, 87, 88, 89, 90, 90]
```

2026-10-26 77 → 2026-11-28 90（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b434396025a7` · [字段定义](../../DATASET.md)*
