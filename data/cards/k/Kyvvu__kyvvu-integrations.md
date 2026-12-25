# Kyvvu/kyvvu-integrations

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Kyvvu/kyvvu-integrations) · [官网](https://www.kyvvu.com) · 组织维护

**为 AI agent 框架接入 Kyvvu 策略引擎的安全集成库**

Kyvvu 策略引擎的集成集合：通过各框架专属包连接 LangChain、LangGraph、CrewAI、Pydantic AI、Claude Code 等，捕获 agent 事件并在工具调用执行前执行引擎的 allow/warn/block 判定。仓库含共享行为模板与集成开发工具，装饰器集成加 CLI 可离线试用，无需账户或 API key；部分集成（Pydantic AI、Hermes）尚未发布，需从源码安装。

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

- 每个集成在工具调用运行前执行 allow/warn/block 判定
- 覆盖 LangChain/LangGraph/CrewAI/Pydantic AI/Claude Code 等多个框架与 harness
- pip 安装装饰器集成后 kyvvu try 即可离线试用，无需账户或 API key
- 提供共享行为模板与集成开发工具

## 适用场景

- 给 LangChain/LangGraph agent 的工具调用加策略检查
- 拦截或警告 agent 的特定工具调用行为
- 离线环境试运行 agent 安全策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Framework and harness integrations for the Kyvvu policy engine,
> L7: capture agent events and enforce the engine's allow, warn, or block decisions.
> L11: |Decorator|Framework|`kyvvu`|README|

## 星数曲线

```mermaid
xychart-beta
    title "Kyvvu/kyvvu-integrations 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `11659176a81f` · [字段定义](../../DATASET.md)*
