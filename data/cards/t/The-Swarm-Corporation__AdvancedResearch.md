# The-Swarm-Corporation/AdvancedResearch

⭐ 41 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/The-Swarm-Corporation/AdvancedResearch) · [官网](https://swarms.ai) · 组织维护

**基于 swarms 的多智能体研究报告生成库：主脑规划、子代理检索、引用核验**

实现 Anthropic 多智能体研究系统论文中 orchestrator-worker 模式的 Python 库，构建在 swarms 框架与 Exa 搜索之上。工作流为：lead researcher 拆解查询并派发子任务，并行搜索子代理用 Exa 检索并记录带编号来源的发现，lead 汇总写报告并按缺口决定追加轮次（默认 2 轮），citation agent 逐条核对引用并生成参考文献。支持会话 JSON 导出、token 与费用统计、多种输出格式（报告/JSON/Markdown），单轮默认运行约 20-60 秒。面向需要自动化文献/网络调研并要求引用可核验的开发者与研究者。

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

- orchestrator-worker 架构：lead 按查询复杂度分配 1 至 max_subagents 个子代理
- citation agent 逐条核对声明与来源文本，修正或移除无支持引用
- 多轮迭代检索：lead 识别缺口后仅为缺口规划下一轮（max_loops）
- get_usage() 输出 token、模型费用与 Exa 搜索费用的逐调用明细

## 适用场景

- 对公司/行业做多来源对比调研并生成带引用的投资研究报告
- 汇总某治疗方向的临床证据并核验每条引用
- 在终端交互式追问，后续问题基于上一轮答案深入

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L12: An implementation of the orchestrator-worker pattern from Anthropic's "How we built our multi-agent research system
> L131: 1. **Plan.** The lead researcher judges the query's complexity and writes one subtask per subagent.
> L146: |**Verified citations**|Every source gets one number shared by all agents. The citation agent checks each claim ag

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/AdvancedResearch 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41]
```

2026-11-22 39 → 2026-12-21 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6a80f243f819` · [字段定义](../../DATASET.md)*
