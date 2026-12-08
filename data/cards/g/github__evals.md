# github/evals

⭐ 36 · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/github/evals) · 组织维护

**为 Copilot 技能/自定义 agent/MCP 工具创建和比较评测的插件**

GitHub 官方维护的 Copilot 定制评测插件，包含六个技能（create/review/improve/run/compare/setup）、三个自动化蓝图、/eval CLI 命令与 Evals Canvas 可视化面板，另附可选的 13 工具 MCP server（默认不注册）。用户将任务转化为评测，运行本地 eval runner，保存结果并在修改后对比两次运行。运行依赖 Node.js、@microsoft/vally-cli、Copilot CLI 与 Git；运行评测会产生 token/credit 费用且需逐次审批。项目为 source available 许可，默认启用遥测，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六个自然语言可调用技能覆盖创建、审查、改进、运行、比较、设置
- 可选 13 工具 MCP server（协议版本 2026-07-28）供其他应用接入
- 保存的评测结果写入项目本地 .copilot/evals/results
- 运行与审批分离：每次 eval 运行需确认执行效果与 token/credit 成本

## 适用场景

- 为自定义 Copilot agent 建立可重复的评测用例
- 修改技能后对比新旧两次运行结果
- 通过 MCP 将 Evals 工具接入其他应用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Create, run and compare tests for your GitHub Copilot skills, custom agents and
> L4: MCP tools. Turn a task into an eval, check the output, and keep the result to
> L11: |Six skills|`create`, `review`, `improve`, `run`, `compare` and `setup` (model-invocable in natural language across

## 星数曲线

```mermaid
xychart-beta
    title "github/evals 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 0 --> 39
    line [3, 4, 5, 11, 14, 16, 17, 18, 21, 25, 30, 33, 35, 36, 36]
```

2026-11-10 3 → 2026-12-08 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f8d0209b42ef` · [字段定义](../../DATASET.md)*
