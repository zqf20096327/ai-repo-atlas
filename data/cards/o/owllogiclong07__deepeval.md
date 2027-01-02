# owllogiclong07/deepeval

⭐ 578 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/owllogiclong07/deepeval) · [官网](https://owllogiclong07.github.io/deepeval/) · 个人维护

**面向 LLM 工程师的 Deepeval 输出评估参考页**

该仓库是 Deepeval 的 Windows 10/11 参考页面（Type Reference），以用户访谈形式介绍这款由 Confident AI 维护的 LLM 输出评估 Python 库的工作流：通过 evaluate() 对测试用例批量打分，用 GEval 自定义评分标准生成逐条通过/失败报告；pytest 中以 assert_test 做单例快速验证，逻辑稳定后再进入批量评估；结果导出 dataframe 附入 PR。页面本身提供一键访问的参考文档链接，许可证标注为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- evaluate() 接收测试用例列表并按 GEval 自定义评分标准输出逐条 pass/fail 报告
- pytest 内 assert_test 提供失败内联栈跟踪的快速验证循环
- 评估结果导出 dataframe，包含 GEval 的 evaluation_steps 评分理由
- 提供 GitHub Pages 上的参考页面，标注一键访问

## 适用场景

- 每次模型或提示词变更后对抽取与摘要输出跑回归评估套件
- 发布前运行评估套件并筛出低于阈值的用例进入人工复核
- 按版本维护评分历史表用于评审交接

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Status Active&nbsp;&nbsp;Windows 10 | 11&nbsp;&nbsp;Type Reference&nbsp;&nbsp;License MIT&nbsp;&nbsp;Version 2026
> L19: An ML engineer at a small document automation startup, three years into building LLM features and one year into usi
> L59: Deepeval is an open source Python library by Confident AI. Python, pytest, and OpenAI or similar providers mentione

## 星数曲线

```mermaid
xychart-beta
    title "owllogiclong07/deepeval 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 631
    line [41, 182, 256, 368, 434, 488, 567, 578, 578]
```

2026-12-24 41 → 2027-01-02 578（+537）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `29f62b466a8a` · [字段定义](../../DATASET.md)*
