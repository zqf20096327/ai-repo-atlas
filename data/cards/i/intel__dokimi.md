# intel/dokimi

⭐ 51 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/intel/dokimi) · [官网](https://intel.github.io/dokimi/) · 组织维护

**度量 skill/文档等上下文是否真正帮助 coding agent 的评测工具**

Dokimi 通过配对开关实验（on/off arm）运行同一问题或编码任务，比较不同上下文条件下的结果，并用同一评分器计算差异与 p-value。支持分析 skill 带来的知识增量（新增/已知晓/仍缺失/变差四种结局）、扫描仓库中过时的指引、生成并比较更短的 skill 版本，以及在 CI 中用 `--fail-on=fail` 门控。需要 Python 3.11+；repo scan 不调用模型，agent 实验需所选 provider 或已登录的 harness 及容器环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配对 on/off 上下文对比，同一 grader 打分并输出 p-value
- skill 知识新颖性分析：区分模型已知晓与新增内容四种结局
- 仓库指引扫描（stale instructions/missing paths），扫描过程不调用模型
- dokimi agent run / replay 支持评分型 coding-agent 会话与离线回放

## 适用场景

- 评估自己编写的 agent skill 是否真正提升模型表现
- 检查代码仓库对 coding agent 的指引是否过期或缺漏
- 在 CI 中门控 agent 指引的回归问题
- 对比 MCP 文档服务器对 agent 问答的帮助程度

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Find out whether your agent's skills, documentation and repository instructions improve its work. Dokimi runs the sa
> L52: Then follow reviewing a skill or repository for the next step and its cost. Agent experiments need the selected pro

## 星数曲线

```mermaid
xychart-beta
    title "intel/dokimi 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 27 --> 53
    line [29, 37, 38, 39, 40, 41, 42, 44, 45, 48, 51, 51]
```

2026-11-13 29 → 2026-12-12 51（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b3caf283ed19` · [字段定义](../../DATASET.md)*
