# paul-wallac3470/dspy

⭐ 670 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/paul-wallac3470/dspy) · [官网](https://paul-wallac3470.github.io/dspy/) · 个人维护

**Windows 平台的 DSPy 提示优化框架参考页面**

DSPy 框架的 Windows 10/11 参考页面与安装入口：面向在法律科技等小型客户场景构建检索与分类管线的 ML 工程师。框架以声明式 Signature 定义输入输出字段，经 BootstrapFewShot/MIPROv2 等优化器编译为提示与权重，产物为可保存的 JSON 程序，并配套评估脚本流程。README 以问答与实战笔记形式描述日常工作流、调试方式与版本升级注意事项，附参考页链接与 MIT 许可声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 Signature + 编译器生成优化后的提示与权重
- BootstrapFewShot/MIPROv2 优化器与指标驱动的工作流
- 编译产物为 JSON 程序，可保存并重编译迭代
- 提供 Windows 安装器入口与在线参考页

## 适用场景

- 在 Windows 上构建并编译 LLM 检索/分类管线
- 用评估脚本与指标追踪模型替换后的回归
- 以 Signature 优先的流程开发 prompt 优化项目

## 场景标签

`RAG` `提示工程` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L1: Dspy - Prompt Optimization Framework on Windows 10/11
> L5:  Dspy, LLM pipelines, prompt compiler, declarative programming, Windows
> L26: Most mornings start by rerunning an evaluation script against last week's compiled program to see if a model swap b

## 星数曲线

```mermaid
xychart-beta
    title "paul-wallac3470/dspy 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 627
    line [49, 185, 264, 369, 434, 498, 560, 575, 575]
```

2026-12-24 49 → 2027-01-02 575（+526）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8729b3e4791c` · [字段定义](../../DATASET.md)*
