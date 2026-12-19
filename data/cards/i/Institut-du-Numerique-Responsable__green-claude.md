# Institut-du-Numerique-Responsable/green-claude

⭐ 97 · Shell · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Institut-du-Numerique-Responsable/green-claude) · [官网](https://institut-du-numerique-responsable.github.io/green-claude/) · 组织维护

**为 Claude Code 提供生态设计规则与本地代码节能审计**

法国负责任数字研究院（INR）发布的 Claude Code 技能/插件：包含 131 条通用生态设计规则（对齐 RGESN 2024 九大家族并新增面向 AI 的托管类）、137 条覆盖 24 种语言/框架的按需加载规则、13 条负责任使用实践与 30 条 token 节制规则。写作时引导模型按规则产出更省资源的代码；附带本地审计脚本 eco-audit.sh，用模式检测器标记问题而不调用模型。可生成 eco-score 密度指标与 RGESN 合规证书，但不保证合规认证或能耗测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 131 条通用规则 + 137 条 24 语言/框架规则，每条带 RGESN/GR491 引用
- 本地模式检测审计，检测阶段不调用模型
- eco-score.sh 输出可跨时间对比的模式密度分数
- 提供 pre-commit 钩子与 GitHub Actions 工作流

## 适用场景

- 让 Claude 写代码时默认遵循生态设计规则
- 对现有代码文件做生态设计审计
- 在 CI 中检查仓库的节能模式密度
- 生成 RGESN 2024 对齐的合规报告

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: **Green Claude** helps Claude Code write code that uses fewer resources, with eco-design rules and a local audit to
> L16: A project by the Institut du Numérique Responsable: **131 general rules, 137 rules for 24 languages and frameworks,
> L78: The audit uses local patterns and detectors, without calling a model for detection. Interpreting its results with C

## 星数曲线

```mermaid
xychart-beta
    title "Institut-du-Numerique-Responsable/green-claude 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 88 --> 97
    line [89, 90, 91, 92, 93, 94, 96, 96]
```

2026-11-20 89 → 2026-12-19 96（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f1de5f75c3d5` · [字段定义](../../DATASET.md)*
