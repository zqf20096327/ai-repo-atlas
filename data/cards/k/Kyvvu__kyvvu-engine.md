# Kyvvu/kyvvu-engine

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Kyvvu/kyvvu-engine) · [官网](https://www.kyvvu.com) · 组织维护

**为 AI agent 做运行时策略管控的引用监视器引擎**

独立的开源策略引擎，在每次工具调用、模型调用和资源访问执行前，依据任务完整历史对照策略进行评估，输出允许、警告或阻止三种判定。进程内运行，无需账号。仓库包含引擎本体、一致性测试用例与命令行工具，通过 YAML manifest 编写策略集，配套 kyvvu-cli 与 kyvvu-integrations（框架适配器、装饰器）协同使用。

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

- 引用监视器在工具/模型调用与资源访问前做策略检查
- 输出 allow/warn/block 三种判定
- YAML manifest 编写策略，pip 安装且无需账号或 API key
- 内置策略场景可本地直接运行

## 适用场景

- 为 LangChain/LangGraph/CrewAI 的 agent 调用加上策略护栏
- 在本地无账号环境下试用策略引擎场景
- 团队按统一 manifest 管理 agent 权限策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: The standalone Kyvvu policy engine, conformance cases and command-line tools.
> L8: pip install kyvvu-engine kyvvu-cli
> L20: Find decorators, framework adapters and harness integrations in

## 星数曲线

```mermaid
xychart-beta
    title "Kyvvu/kyvvu-engine 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7d92ea3437ca` · [字段定义](../../DATASET.md)*
