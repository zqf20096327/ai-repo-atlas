# The-Swarm-Corporation/AdvancedResearch

⭐ 41 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/The-Swarm-Corporation/AdvancedResearch) · [官网](https://swarms.ai) · 组织维护

**基于 Swarms 的多智能体研究系统实现**

按 Anthropic 论文《How we built our multi-agent research system》实现 orchestrator-worker 模式的 Python 库：lead researcher 拆解查询并规划子任务，并行搜索子代理经 Exa 检索，lead 汇总写报告，citation agent 核对每条声明与来源。支持批量查询、多轮补缺、流式输出、JSON/Markdown 导出与 token/成本追踪。面向需要生成带引证研究报告的开发者，模型与 token 上限在初始化时配置。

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

- orchestrator-worker 架构：lead 按查询复杂度扩展 1 到 max_subagents 个子代理
- citation agent 核验每条声明并生成 references 章节
- 默认一轮 20-60 秒，提供 token 与模型/Exa 成本逐调用统计
- 支持 JSON 会话导出与多种输出格式（报告/历史/JSON/Markdown）

## 适用场景

- 对开放性问题生成带引证的深度研究报告
- 金融/医疗等领域做多来源证据综述
- 终端交互式问答并多轮追问
- 批量处理多个研究查询并导出会话

## 场景标签

`多智能体` `科研工具` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L12: An implementation of the orchestrator-worker pattern from Anthropic's "How we built our multi-agent research system
> L135: 2. **Search.** Subagents run in parallel. Each runs its searches on Exa in parallel, reads the results, and record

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2f5de436183b` · [字段定义](../../DATASET.md)*
