# voracompute/agent-token-traces

⭐ 4 · HTML · MIT · 推送 2026-12-14 · [GitHub](https://github.com/voracompute/agent-token-traces) · [官网](https://voracompute.github.io/agent-token-traces/viewer.html) · 组织维护

**面向开发者的编码 agent token 消耗离线数据集与查看器**

收录 144 次 coding-agent 运行的 1,137 条请求的 token 计数数据，附浏览器离线查看器（无需服务器与 API key）与 Python 标准库工具，用于比较会话总输入、单请求峰值输入与输出上限，并可加载自有会话 CSV 复算。数据覆盖 8 个 agent、3 个任务、两次模型队列，仓库明确说明样本规模小、不能用于对 agent 或模型排名；代码为 MIT，测量数据为 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,137 条请求 / 144 次运行记录，含总输入、峰值与输出上限列
- 浏览器离线查看器，无服务器、无 API key，可加载自有 CSV
- verify.py 与 unittest 脚本仅用 Python 标准库校验哈希并重算汇总
- 任务套件可重建每个任务的起始文件与原始评分检查

## 适用场景

- 分析自己编码 agent 会话的 token 用量分布
- 研究重复系统指令与工具定义对上下文体积的影响
- 离线核对 agent 运行数据的哈希与派生列

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Download the offline viewer** and save it as `viewer.html`, or open the file from a local checkout. Explore 144 re
> L57: - Request counts, run totals and cohort summaries cover eight agents, three synthetic tasks, three repetitions and 
> L62: We selected the example with the largest total input among complete Qwen4 runs. The other two repetitions used 211,

## 星数曲线

```mermaid
xychart-beta
    title "voracompute/agent-token-traces 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3a732764b6c7` · [字段定义](../../DATASET.md)*
