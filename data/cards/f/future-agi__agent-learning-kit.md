# future-agi/agent-learning-kit

⭐ 144 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/future-agi/agent-learning-kit) · [官网](https://futureagi.com) · 组织维护

**AI Agent 测试、仿真、红队与优化的本地 SDK/CLI 工具包**

由 Future AGI 维护的 Apache-2.0 开发者工具包，将 simulate、evals、optimize 三个引擎整合为 SDK 与 CLI（agent-learn）：支持本地世界与任务仿真、提示与输出评估、运行时契约与轨迹检查、红队攻击活动，以及覆盖提示/智能体/多智能体交互的优化搜索。全部流程可离线运行、无需 API key，并可将结果固化为可回放工件用于 CI 发布门禁；提供 Python 与 TypeScript 两种 SDK。面向开发 AI Agent 工作流的开发者。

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

- simulate/evals/optimize 三引擎合一：仿真、评估、优化、红队四类工作流
- 可离线全流程运行，无 API key 与网络依赖
- harness 可读取 agent 源码自动构建世界与测试场景，终端或网页对话驱动
- release-check/release-proof 本地发布门禁与可回放工件

## 适用场景

- 在 CI 中为 Agent 工作流加评估与回归门禁
- 发布前对 Agent 跑红队攻击活动
- 对提示词、记忆、检索质量做本地评估
- 对 LangChain/LangGraph 等框架接入层做探针测试

## 场景标签

`模型评测` `提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L21: Agent Learning Kit is the local-first SDK and CLI for testing, simulating,
> L31:  retrieval, safety, and robustness evidence.

## 星数曲线

```mermaid
xychart-beta
    title "future-agi/agent-learning-kit 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 128 --> 145
    line [129, 130, 131, 133, 134, 136, 137, 140, 142, 144, 144]
```

2026-12-02 129 → 2026-12-31 144（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d37aeb5101a5` · [字段定义](../../DATASET.md)*
