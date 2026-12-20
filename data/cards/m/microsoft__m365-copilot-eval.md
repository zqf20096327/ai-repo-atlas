# microsoft/m365-copilot-eval

⭐ 20 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/m365-copilot-eval) · 组织维护

**评测 M365 Copilot agent 与插件的 CLI 工具**

微软提供的命令行评测工具，用于对已部署的 Microsoft 365 Copilot agent 与插件运行可重复测试，输出 HTML/JSON/CSV 结果。内置 Relevance、Coherence 等 9 种评估器（LLM 类、计数类、字符串匹配类），支持 JSON 数据集定义单轮与多轮对话测试；裁判后端可选 GitHub Copilot 或 Azure OpenAI。需 Node.js 24.12+、M365 Copilot 许可与租户管理员批准；V2 处于 Preview，默认执行行为有变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- runevals CLI 评估已部署 agent 与插件，输出 HTML/JSON/CSV
- 9 种内置评估器，含需 LLM 裁判与非 LLM 的确定性检查
- GitHub Copilot 与 Azure 两种 judge 后端
- JSON 数据集支持单轮、多轮与逐项/逐轮覆盖评估器

## 适用场景

- 对部署的 M365 Copilot agent 做回归测试
- 评估插件在 Copilot 中的调用效果
- 无人值守批量运行评测并导出结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Evaluate Microsoft 365 Copilot agents and plugins (in V2 Preview). Run repeatable tests and review results in HTML, 
> L13: **Choose a version:** V1 uses the npm `latest` tag and includes agent evaluations, GitHub Copilot and Azure judges,
> L137: **Relevance** and **Coherence** run by default. Choose checks based on what you need to verify:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/m365-copilot-eval 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-20"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-21 17 → 2026-12-20 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d7d2c45e94cb` · [字段定义](../../DATASET.md)*
