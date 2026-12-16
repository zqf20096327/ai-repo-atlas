# future-agi/agent-learning-kit

⭐ 131 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/future-agi/agent-learning-kit) · [官网](https://futureagi.com) · 组织维护

**面向 AI agent 开发者的本地优先测试、仿真、红队与优化 SDK/CLI**

Agent Learning Kit 是 Future AGI 开源的本地优先 SDK 与 CLI（Python 包 agent-learning-kit、CLI agent-learn、TypeScript 包），将 simulate、evals、optimize 三个引擎合并为一个可复现的循环：仿真 agent 工作流、评估提示/输出/运行时契约/轨迹/记忆/检索/安全、优化薄弱层，并生成可回放的发布工件与本地发布门禁。提供 harness：指向 agent 源码即自动构建世界与测试场景，可经终端或 localhost:8777 网页对话驱动。快速起步完全离线、无需 API key；接入 Future AGI 平台评测为可选模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- simulate/evals/optimize 三引擎四工作流（红队复用 simulate 与 evals）
- harness 指向 agent 源码自动构建环境与已验证的测试场景
- 本地发布门禁 release-check/release-proof 产出可回放发布证据
- 框架适配探针覆盖 LangChain/LangGraph/LlamaIndex/AutoGen/CrewAI/MCP 等

## 适用场景

- 在 CI 中对 agent 工作流做仿真、评估与回归回放
- 对提示、记忆、检索、安全与鲁棒性做证据化评估
- 运行红队活动检查 agent 的持久状态与自适应行为
- 搜索优化提示、多 agent 交互与工作流配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: Agent Learning Kit is the local-first SDK and CLI for testing, simulating,
> L31:  retrieval, safety, and robustness evidence.

## 星数曲线

```mermaid
xychart-beta
    title "future-agi/agent-learning-kit 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-23", "2026-11-26", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 127 --> 132
    line [128, 129, 128, 129, 130, 131, 131]
```

2026-11-17 128 → 2026-12-16 131（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b5dc692d9a54` · [字段定义](../../DATASET.md)*
