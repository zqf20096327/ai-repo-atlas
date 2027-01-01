# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio/blob/main/docs/README.md) · 个人维护 · 中文 README

**用自己的任务比较本地 LLM，复测旧失败再决定是否换模**

一个本地运行的模型评估工作台：在同一组自有任务上对比两个模型、量化版本或 LoRA 适配器，记录每次回答与等待时间，并生成建议切换/保留/继续收集证据的报告。支持保存失败用例，在新模型发布后于同一项目与场景下复测。支持配对重试提升可比任务数、匿名评审后揭示模型身份、并发负载测试与首次出字延迟阈值重放。源码运行需 Git 与 Node.js 22.13+，示例无需模型权重或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 保存失败用例并在新模型上自动复测，报告给出切换/保留/证据不足判定
- 配对重试机制提升可比任务数（示例中 3/6 提升至 5/6）
- 并发负载与延迟阈值测试，支持无推理重放已保存运行
- 支持匿名对比评审写作/翻译/代码后再揭示模型身份

## 适用场景

- 在新模型或量化版本发布后决定是否替换现有本地模型
- 评估 LoRA 适配器是改进了答案质量还是仅改变格式
- 测试本机在并发请求下的延迟与吞吐是否达标
- 复测此前保存的失败用例验证新模型是否修复

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Should you switch local models?** Compare two models, quantizations or LoRA adapters on your own tasks. Inspect th
> L30: 2. **Run your own comparison.** Open Evaluate an upgrade, connect your local server, and pick two configurations. U

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-16", "2027-01-01"]
    y-axis "stars" 78 --> 83
    line [81, 82, 81, 79, 79]
```

2026-12-02 81 → 2027-01-01 79（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0ac4b4faf9cc` · [字段定义](../../DATASET.md)*
