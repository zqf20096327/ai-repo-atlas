# loopgain-ai/loopgain

⭐ 126 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/loopgain-ai/loopgain) · [官网](https://loopgain.ai) · 组织维护

**AI agent 循环的开源成本控制器：收敛即停、劣化前回滚**

以 Python 库形式为迭代式 AI 工作流提供终止策略：替代固定 max_iterations 上限，按迭代实时测量经验环路增益并分类误差轨迹，输出五种状态（快速收敛/收敛/停滞/振荡/发散），停机时从缓冲区返回误差最低的历史输出。用户需自行提供可测误差信号（如失败测试数、schema 违规数）。提供 LangGraph、CrewAI、AutoGen、LangChain、OpenAI Agents SDK、Claude Agent SDK 适配器；纯 Python 无运行时依赖，支持 Python 3.10+。限制：检测收敛而非正确性，效果取决于用户验证器质量。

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

- 基于 Barkhausen 准则的停机-回滚策略，实时输出环路增益时间序列
- 五状态轨迹分类器，含 t 检验显著性判据，停机返回误差最低历史输出
- 预置 LangGraph/CrewAI/AutoGen/LangChain/OpenAI Agents SDK/Claude Agent SDK 适配器
- 纯 Python、无运行时依赖，附 2,000 次配对试验的可复现基准仓库

## 适用场景

- 为 verify-revise 或 self-refinement 循环设置停机与回滚
- 控制带 linter 反馈的代码生成循环的 token 花费
- 带自校正的 RAG 流程中替代固定迭代上限
- 团队层面自托管仪表盘监控各 loop 的稳定性与成本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: Works for **any iterative AI workflow with a measurable error signal** — verify-revise loops, refinement passes, to
> L38: pip install loopgain

## 星数曲线

```mermaid
xychart-beta
    title "loopgain-ai/loopgain 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 125 --> 128
    line [127, 126, 126]
```

2026-11-25 127 → 2026-12-24 126（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `71ebf9db3d2a` · [字段定义](../../DATASET.md)*
