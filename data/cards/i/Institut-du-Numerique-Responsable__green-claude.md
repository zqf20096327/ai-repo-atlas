# Institut-du-Numerique-Responsable/green-claude

⭐ 92 · Shell · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Institut-du-Numerique-Responsable/green-claude) · [官网](https://institut-du-numerique-responsable.github.io/green-claude/) · 组织维护

**让 Claude Code 按绿色软件规则写代码并提供本地生态审计的技能插件**

由法国负责任数字研究所（INR）发布的 Claude Code 技能/插件，内含 131 条通用生态设计规则（对齐 RGESN 2024 九大族并新增 AI 托管类）、24 种语言/框架的 137 条语言级规则、13 条负责任使用实践与 30 条 token 节约规则。技能在 Claude 写码时加载以引导模型选择；附带本地审计脚本 eco-audit.sh 与 eco-score.sh，用模式检测器标记候选问题，检测不调用模型，不认证 RGESN 合规也不测量能耗。可选 hooks 在写码操作后运行审计。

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

- 131 条通用规则对齐 RGESN 2024 全部 78 条官方准则，每条带 rgESN/GR491 引用
- 24 种语言/框架的语言级规则按文件扩展名过滤加载
- 本地模式审计与 eco-score 密度评分，检测不调用模型
- 提供 pre-commit 钩子与 GitHub Actions 工作流两种可选检查点

## 适用场景

- 让 Claude 在写代码时默认应用生态设计规则
- 对现有代码文件做生态设计审计并按密度跟踪
- 在 CI 中对每次 PR 运行规则测试套件
- 为团队建立 RGESN/GR491 合规检查清单

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: **Green Claude** helps Claude Code write code that uses fewer resources, with eco-design rules and a local audit to
> L18: The skill guides the model when loaded; its application is not guaranteed on every response. The audit flags candid
> L78: The audit uses local patterns and detectors, without calling a model for detection. Interpreting its results with C

## 星数曲线

```mermaid
xychart-beta
    title "Institut-du-Numerique-Responsable/green-claude 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 76 --> 93
    line [85, 77, 87, 88, 89, 90, 91, 92, 92]
```

2026-11-02 85 → 2026-12-05 92（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `874a7660f033` · [字段定义](../../DATASET.md)*
