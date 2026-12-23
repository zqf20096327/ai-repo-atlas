# The-Swarm-Corporation/AdvancedResearch

⭐ 41 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/The-Swarm-Corporation/AdvancedResearch) · [官网](https://swarms.ai) · 组织维护

**多智能体引文研究报告生成系统：规划-并行检索-核查引用**

实现 Anthropic 论文中 orchestrator-worker 模式的多智能体研究系统，基于 Swarms 框架与 Exa 搜索构建。主研究员拆解查询并为每个子任务生成搜索子代理，子代理并行检索并记录带编号来源的发现，主研究员撰写报告并决定是否需要补查轮次，引用代理逐条核对声明与源文本并剔除无依据引用。支持多轮研究、流式输出、JSON/Markdown 导出与 token/成本追踪。以 PyPI 包提供，需设置 OpenAI/Anthropic/Groq 等模型密钥与 Exa 密钥，单轮默认运行 20-60 秒并产生模型与搜索费用。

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

- orchestrator-worker 架构：主研究员按查询复杂度分配 1 至 max_subagents 个子代理
- 引用代理逐条核对声明与源文本，仅保留被实际引用的来源
- 多轮研究：主研究员针对缺口规划补充轮次（max_loops）
- get_usage() 报告 token、模型成本与 Exa 搜索成本分项

## 适用场景

- 为投资论证做多公司比较研究并保留引文
- 检索临床证据并生成带参考文献的报告
- 批量处理多个研究问题并导出会话记录

## 场景标签

`多智能体` `科研工具` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L12: An implementation of the orchestrator-worker pattern from Anthropic's "How we built our multi-agent research system
> L138: 2. **Search.** Subagents run in parallel. Each runs its searches on Exa in parallel, reads the results, and record
> L140: 4. **Cite.** The citation agent checks each claim against the source text and fixes or removes unsupported citatio

## 星数曲线

```mermaid
xychart-beta
    title "The-Swarm-Corporation/AdvancedResearch 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-21", "2026-12-23"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-24 39 → 2026-12-23 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8b44d82354f6` · [字段定义](../../DATASET.md)*
