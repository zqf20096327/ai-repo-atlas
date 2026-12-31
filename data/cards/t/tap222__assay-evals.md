# tap222/assay-evals

⭐ 22 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/tap222/assay-evals) · [官网](https://docai-eval.vercel.app) · 个人维护

**AI 应用与 agent 的行为回归测试工具库**

Assay 提供 AI 应用与 agent 的行为回归测试：Python 侧为 pytest 插件，JS/TS 侧提供 Jest/Vitest 辅助函数，并配 GitHub Action 作 PR 检查。每个测试用例与其上次通过运行逐项比较，输出检查、工具调用顺序、成本与上下文的变化；通过多次重试区分真实回归与随机波动；提供行为 diff、防检查被放宽的 PR 门禁，以及文档抽取的字段级指标（字段、行项目、表格、OCR、分割、置信度）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pytest 插件与 Jest/Vitest 辅助函数，每个用例与上次通过运行对比
- 多次重试区分真实回归、噪声与无法判定，退出码 0/1/6
- PR 检查防止删除或放宽断言/检查，需维护者标注才能通过
- 文档抽取指标：字段、行项目、表格（TEDS）、OCR、分割、置信度门禁

## 适用场景

- 改 prompt 或换模型后，在 CI 中拦截 AI 行为回归
- 对文档抽取管道按字段设阈值发布门禁
- 评估 RAG 回答的忠实性与引用有效性
- 检测 agent 的循环执行与重复扣款类缺陷

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4:  Behavioral regression testing for AI apps and agents in Python and TypeScript: a pytest plugin, a Jest and Vitest h
> L30: changed or whether it matters. Assay compares every test case with its own last passing run, then
> L61: pytest --assay tests/ai    # each case against its last passing run; exit 1 on a regression

## 星数曲线

```mermaid
xychart-beta
    title "tap222/assay-evals 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-12-02 23 → 2026-12-31 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4dc4e5744313` · [字段定义](../../DATASET.md)*
