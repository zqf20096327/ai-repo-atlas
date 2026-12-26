# moti4k/RigorML

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/moti4k/RigorML) · 个人维护

**让 Codex/Claude Code 跑可审计 ML 实验的技能包**

以 Codex 技能与 Claude Code 插件形式分发的 ML 实验工具集：由九个技能引导 agent 从任务简报出发复现基线、在同一数据划分上对比改动、验证导出预测并生成含证据的报告。提供 auto/audit/eda/studio 等子命令，Studio 网页界面展示训练曲线、队列与资源占用。CPU demo 使用 scikit-learn 自带数据且无需 API key，支持 Linux/macOS，Windows 为实验性路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个技能链接到现有项目，agent 按任务卡运行实验并审计证据
- Studio 本地网页界面展示学习曲线、队列、内存占用与运行对比
- 预测导出复现验证与审计子命令（audit/eda verify）
- 支持数据大于内存的分批扫描与中断续跑

## 适用场景

- 用 Codex/Claude Code 复现我的训练基线并在同一划分上测试改进
- 给 agent 设定预算与截止时间，让它选择下一个值得做的实验
- 本地查看训练曲线、对比匹配数据划分上的运行质量
- 分析模型预测错误的成因并检验更简单的解释

## 场景标签

`编码 Agent` `模型评测` `MLOps` · 领域:编码与开发

## 证据(README 行号)

> L10: **Run machine learning experiments with Codex or Claude Code.** Train a baseline, compare changes on the same data 
> L76: In a new chat for this project, look for **RigorML** or `using-rigorml` in the skill picker. You can also ask Codex

## 星数曲线

```mermaid
xychart-beta
    title "moti4k/RigorML 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `f1755850f77b` · [字段定义](../../DATASET.md)*
