# Institut-du-Numerique-Responsable/green-claude

⭐ 97 · Shell · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Institut-du-Numerique-Responsable/green-claude) · [官网](https://institut-du-numerique-responsable.github.io/green-claude/) · 组织维护

**让 Claude Code 按生态设计规则写代码并提供本地审计的技能插件**

由法国负责任数字研究院（INR）维护的 Claude Code 技能/插件：加载后引导模型按资源节约规则写代码，规则库含 131 条通用规则（对齐 RGESN 2024 九大族）、24 种语言/框架的 137 条规则、13 条负责任使用实践与 30 条 token 节约规则，并新增 AI 托管类别。附带本地审计脚本 eco-audit.sh，用模式匹配检测缺陷候选，不调用模型；另有 eco-score.sh 密度计分与 eco-conformite.sh 合规率报告（测试中功能）。限制：技能加载不保证每条响应都遵循，审计不认证 RGESN 合规、不测量能耗。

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

- 131 条通用规则 + 137 条语言规则，全部引用 RGESN/GR491 具体条目，CI 校验准则映射
- 本地模式匹配审计脚本，检测不调用模型
- eco-score.sh 按代码量加权计分，支持 --json 留存
- 同一技能可打包上传至 Claude.ai 与 Claude API 渠道

## 适用场景

- 让 Claude 写代码时默认遵循生态设计与资源节约规则
- 对现有代码文件做生态设计审计
- 在 CI 中跑规则测试并输出代码模式密度
- 生成基于 RGESN 78 条准则的合规率报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Green Claude** helps Claude Code write code that uses fewer resources, with eco-design rules and a local audit to
> L18: The skill guides the model when loaded; its application is not guaranteed on every response. The audit flags candid
> L79: The audit uses local patterns and detectors, without calling a model for detection. Interpreting its results with C

## 星数曲线

```mermaid
xychart-beta
    title "Institut-du-Numerique-Responsable/green-claude 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 88 --> 98
    line [89, 90, 91, 92, 93, 94, 96, 97, 97]
```

2026-11-25 89 → 2026-12-24 97（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `889b6b5e0991` · [字段定义](../../DATASET.md)*
