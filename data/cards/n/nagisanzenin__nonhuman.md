# nagisanzenin/nonhuman

⭐ 298 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/nagisanzenin/nonhuman) · 个人维护

**降低编码 agent token 消耗的技能/规则集**

nonhuman 是一套供编码 agent 加载的技能与规则文件，指示 agent 批量调用工具、只读取相关代码并缩短回复，同时保留测试与安全检查。README 报告在 SWE-Bench Pro 的 16 个 Python 任务、5 个模型上成本下降 18–42%，并提供成本计算公式与基准数据。支持 Claude Code 插件、AGENTS.md、Gemini CLI 及多家编辑器规则路径安装；仅 Opus 评估为预注册，任务仅来自 3 个仓库，每条件仅运行一次。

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

- 通过技能指令批量工具调用、减少代码读取与回复长度
- 16 个 SWE-Bench Pro 任务上报告 18–42% 成本下降（80 对中 76 对更低）
- 提供成本方程与缓存读写/推理 token 的计费分解
- 提供 scripts/verify.py 用 Python 标准库复算 Opus 结果

## 适用场景

- 给 Claude Code、Cursor 等编码 agent 安装省 token 规则
- 在已有 AGENTS.md 的项目中合并本规则
- 复算基准数据核验成本下降结论

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **nonhuman helps coding agents use fewer tokens.** The skill tells agents to batch tool calls, read only relevant co
> L30: ## Install
> L117: We ran each model on the same **16 held-out Python tasks** from the SWE-Bench Pro hard split. We tested each task 

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nonhuman 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 93 --> 316
    line [111, 138, 142, 145, 146, 149, 150, 151, 154, 168, 223, 268, 272, 287, 298]
```

2026-12-02 111 → 2026-12-21 298（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `970481ceaa14` · [字段定义](../../DATASET.md)*
