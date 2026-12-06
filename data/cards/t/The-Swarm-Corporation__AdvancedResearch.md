# The-Swarm-Corporation/AdvancedResearch

⭐ 40 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/The-Swarm-Corporation/AdvancedResearch) · [官网](https://swarms.ai) · 组织维护

**多智能体研究报告生成系统：主控规划、子代理并行检索并核验引用**

实现 Anthropic 论文《How we built our multi-agent research system》中 orchestrator-worker 模式的 Python 库，基于 Swarms API 与 Exa 搜索构建：主研究代理拆解查询、并行搜索子代理各自检索并记录带编号来源，主代理撰写报告并判断是否需追加研究轮次，引用代理逐条核验声明与源文匹配。每个代理是一次 Swarms API 调用，仅需 SWARMS 与 EXA 两个 API key 及 httpx。支持批量运行、JSON 导出、多种输出格式与 token/成本追踪。默认单轮运行约 20-60 秒；Swarms API 请求 30 秒超时，高 max_tokens 的慢模型可能在报告步骤超时。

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

- orchestrator-worker 架构：主代理规划子任务，搜索子代理并行执行
- 引用核验代理逐条检查声明与源文，仅列出实际引用的来源
- 按查询复杂度伸缩子代理数量（1 到 max_subagents），最多 max_loops 轮迭代研究
- usage tracking 输出 token 数、Swarms 成本与 Exa 搜索成本明细

## 适用场景

- 让多个搜索子代理并行调研开放性问题并产出带引用报告
- 批量处理多组研究查询
- 需要核验每条声明有源文支撑的研究任务
- 投资研究等领域的示例流程参考

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L11: An implementation of the orchestrator-worker pattern from Anthropic's "How we built our multi-agent research system
> L126: |**Swarms API only**|Every agent is a `/v1/agent/completions` call with any model the API supports. No framework, 

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/AdvancedResearch 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-15", "2026-11-26", "2026-12-06"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-06 38 → 2026-12-06 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a28bd37efa14` · [字段定义](../../DATASET.md)*
