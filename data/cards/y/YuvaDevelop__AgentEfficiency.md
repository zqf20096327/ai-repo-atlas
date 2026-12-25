# YuvaDevelop/AgentEfficiency

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/YuvaDevelop/AgentEfficiency) · 个人维护

**为 AI 编码 agent 降低 token 开销的技能+工具包**

提供一个技能加一个名为 og 的小型工具，按任务规模路由到成本最低的执行层：文档以 ObjectGraph 按需读取片段、精简的 ae-worker 子 agent（19.5K 固定提示）、STE-LEAN 精简通信协议与输出压缩。附带 bench/ 目录的可复现基准（fixture 构建、隐藏测试评分、用量统计）。README 自述基准 n=1 且数值依赖机器配置，Python 3.9+ 仅用标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ObjectGraph 将大文档转为节点图，agent 按需读取片段，选区有风险时回退整文件
- ae-worker 精简 agent 与共享事实台账（og kb）减少重复研究
- 提供 first_call.py 测量各 agent 首次调用的 token 组成
- og 转换为字节级无损，SQLite(WAL) 索引供并行 agent 共享

## 适用场景

- 为使用 Claude Code 等 agent 的团队降低多 agent 任务的 token 账单
- 测量并分析自己环境里子 agent 首调用的缓存写入开销
- 让并行 worker 共享已确认的事实，避免重复读文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **AgentEfficiency** is the result: one skill + one tiny tool that route every task to the cheapest setup
> L40: |**Claude Code** (everything: skill, agent, og tool, hook, MCP)|`python install.py --claude`|
> L61: |**2. Router + lean agents**|who does the work|1-3 tool calls stay inline. Parallel work goes to `ae-worker` (5 too

## 星数曲线

```mermaid
xychart-beta
    title "YuvaDevelop/AgentEfficiency 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-21 6 → 2026-12-25 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `73bf7448a0fb` · [字段定义](../../DATASET.md)*
