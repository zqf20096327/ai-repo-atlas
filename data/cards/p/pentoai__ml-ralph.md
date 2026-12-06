# pentoai/ml-ralph

⭐ 43 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/pentoai/ml-ralph) · 组织维护

**面向 ML 研究者的自主实验循环 agent，以 Claude 为执行引擎**

ml-ralph 是一个后台运行的自主 ML 实验编排工具：用户以 CLI、MCP 客户端或 TUI 三种方式操作同一组操作集，后台进程在断连后继续运行。核心机制是不信任 agent 自报结果的验证层：要求项目提供 PRD、eval 契约与可选的密封 holdout，每次 eval 绑定 git commit SHA，由 runner 自行评分、审查并决定晋升与完成。采用 4 阶段认知循环（UNDER→STRATEGIZE→EXECUTE→REFLECT），支持双 worker 并行（各自 git worktree）与 USD/GPU 时长/迭代数预算上限。依赖 Bun、git、Python 及已认证的 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- runner 独立评分与晋升裁决，agent 只能提交候选（<candidate_complete>）
- 每次 eval 绑定 git commit，未提交更改时拒绝评分
- MCP server 暴露 15 个 typed 工具、8 类资源与 3 个 prompt
- 双 worker 并行迭代，共享预算并以 seed-noise margin 仲裁

## 适用场景

- 让 agent 在后台自主迭代跑 ML 实验并产出经过验证的候选
- 为实验配置密封 holdout 与预算上限防止过拟合晋升
- 通过 MCP 在 Claude Code 或 IDE 中让 agent 操作实验流程

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L6: An autonomous ML research loop that does not take the agent's word for its results. ml-ralph runs the experiment loo
> L8: You operate it from the **CLI**, from any **MCP client** (Claude Code, pi, an IDE) or in a small **TUI**. All three 
> L54: - Claude Code CLI, installed and authenticated (it is the research agent)

## 星数曲线

```mermaid
xychart-beta
    title "pentoai/ml-ralph 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-26", "2026-11-28", "2026-12-06"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-06 40 → 2026-12-06 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `06c758aeb8e1` · [字段定义](../../DATASET.md)*
