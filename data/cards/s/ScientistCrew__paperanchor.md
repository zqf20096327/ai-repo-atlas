# ScientistCrew/paperanchor

⭐ 14 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ScientistCrew/paperanchor) · [官网](https://scientistcrew.github.io/paperanchor/) · 组织维护

**为 Claude Code 写作 agent 校验论文数字可复现性的插件**

一个 Claude Code 插件与 CLI 工具：要求 agent 在论文每个标注数字旁留下 Python recipe（写在 paper/sources.py），并在每次编辑时由 hook 重新运行该 recipe，数值不匹配即反馈给 agent 在同一轮修正。检查为确定性纯 Python、无依赖、无模型调用，支持 feedback/gate/log/generate 四种模式，另提供 CI 用的 paperanchor check 与 pre-commit git hook，覆盖不使用 Claude Code 的工作流。附带 AnchorBench（60 篇 arXiv 论文、10 个真实仓库、300 个人工核对数字）与技术报告。限制：recipe 本身错误时检查会通过，未标注的历史数字与小整数不在检查范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编辑时自动重算每个标注数字的 Python recipe，偏差即反馈给 agent
- 检查为确定性纯 Python、零依赖、0 模型调用
- 提供 CLI、CI 集成与 pre-commit git hook，覆盖无 Claude Code 场景
- 附带 AnchorBench 基准与技术报告（arXiv 2611.39561）

## 适用场景

- 用 coding agent 撰写论文时确保结果数字与仓库数据一致
- 在 CI 或 pre-commit 中复核论文中标注的数字
- 用 generate 模式让重跑实验后自动回填论文数值

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L14: Nothing in that loop checks that a typed number follows from the data. PaperAnchor does, at the moment the number i
> L15: typed. The agent leaves a short Python recipe beside each number, and a Claude Code hook reruns it on every edit. A
> L208: The hooks target Claude Code. Any other agent or editor is covered by `paperanchor check` in CI and by the git

## 星数曲线

```mermaid
xychart-beta
    title "ScientistCrew/paperanchor 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-09 13 → 2026-12-11 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `78ba713d9464` · [字段定义](../../DATASET.md)*
