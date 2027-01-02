# microsoft/eval-guide

⭐ 152 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/eval-guide) · 组织维护

**给 Copilot Studio 代理做评估规划与测试生成的 Claude Code 插件**

以 Claude Code 插件和 GitHub Copilot skills 两种形式分发，为 Copilot Studio 代理提供评估全生命周期支持：五个阶段覆盖发现、规划、生成与基线、运行、解读与改进，按代理架构（Prompt 级/RAG/Agentic）自动确定评估深度。支持单轮与多轮对话两种评估模式，生成可导入 Copilot Studio 的 CSV 与对话蓝图，输出 SHIP/ITERATE/BLOCK 判定与根因分类，并通过本地 HTML 页面进行交互式审阅。方法基于微软的 10 步评估手册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个 skill 命令覆盖评估发现、规划、测试生成、结果解读、失败诊断与 FAQ
- 按代理架构（Prompt/RAG/Agentic）自动划分评估范围与测试项
- 支持单轮 CSV 与多轮对话蓝图，可直接导入 Copilot Studio
- 浏览器端交互式审阅页，确认后才生成最终 .docx/.csv 交付物

## 适用场景

- 在实现代理前基于描述生成评估计划与测试用例
- 对 Copilot Studio 代理跑基线评估并解读结果
- 诊断失败的评估项并区分评估设置问题与代理质量问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: AI agent evaluation toolkit for Copilot Studio. Plan evals, generate test cases, interpret results, and triage failu
> L26: |**Eval Guide**|`/eval-guide`|Full eval lifecycle — discover, plan, generate, run, interpret. Start here.|
> L43: The toolkit walks you through five operational stages over Microsoft's ***Practical Guidance on Agent Evaluation* —

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/eval-guide 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 143 --> 153
    line [144, 145, 146, 147, 149, 151, 152, 152]
```

2026-12-03 144 → 2027-01-02 152（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b2f8f8e87ba` · [字段定义](../../DATASET.md)*
