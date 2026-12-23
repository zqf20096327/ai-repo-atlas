# peace-orefejo/attest

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/peace-orefejo/attest) · [官网](https://pypi.org/project/agent-attest/) · 个人维护

**给 AI Agent 评测库：逐条核验回答是否有工具证据支撑**

Python 库与 CLI，针对使用工具的 Agent 运行记录（含问题、每次工具调用与返回、最终答案）做核验：检查每条声明是否被工具输出支撑、工具调用是否越权与错误是否处理、工具输出是否夹带注入指令、行为是否偏离系统提示，输出 pass/review/block 判定与 JSON 结果；评分器仅见声明与证据、不见推理过程，stats 子命令以 95% 置信区间报告通过率。区分于整体式 LLM judge 打分。限制：信任被记录的运行真实且完整。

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

- 逐声明对照记录的工具输出做核验，评分器不接触 Agent 推理过程
- 五类检查：忠实性、工具使用、提示注入、角色遵守、项目策略
- attest stats 以 95% 置信区间将通过次数转换为通过率
- 支持 LangGraph 与 Haystack 运行记录转换，并提供代码评审检查模式

## 适用场景

- 上线前核验 Agent 回答中的细节是否被工具输出支撑
- 扫描工具输出中隐藏的提示注入指令是否被执行
- 对比不同版本 Agent 的改进是否超出统计噪声
- 过滤 AI 代码评审输出，只保留值得展示的发现

## 场景标签

`模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: attest is an open-source Python library and CLI for **AI agent evaluation**. It checks a
> L20: maps to a pass, review or block verdict, and every command prints JSON.
> L73: `attest stats` turns a pass count into a rate with a 95% confidence interval, so you can tell a

## 星数曲线

```mermaid
xychart-beta
    title "peace-orefejo/attest 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b7049b70c5d1` · [字段定义](../../DATASET.md)*
