# bzdvdn/reactifact

⭐ 82 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**Python 类型化 Flow 图运行时：构建可审计、可重放的 agent**

Reactifact 是一个 Python 库，提供类型化、响应式的 agent 图运行时：节点以类型化输入/返回声明，运行时根据 artifact 状态派生执行顺序，支持 stages、生命周期端口、版本化 artifact 与溯源。内置 contracts、ScenarioLab 场景测试、数据集评测、traces 与确定性重放，HITL 以 PendingQuestion 可恢复状态实现，LLM 仅负责措辞、数值由 Python 计算。核心仅 3 个依赖，离线运行无需 API key；同一管道可作为库、CLI、HTTP 服务、daemon 或 MCP 工具运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化 Flow 图：运行时从 artifact 状态派发执行，无需手写边或共享 state dict
- 每个派生 artifact 链接输入，答案携带 context hash，支持确定性重放
- contracts、场景测试、数据集评测、traces 与 CI 门禁内建于同一运行时
- 一条管道多形态运行：CLI / HTTP(SSE) / daemon / MCP 适配器

## 适用场景

- 构建需要溯源与审计的 Python agent 应用
- 在 CI 中以 contracts/scenarios/evals 门禁 agent 质量
- 本地离线开发与测试 LLM agent（FakeLLM/ReplayLLM 无需密钥）
- 将同一管道以 MCP 工具或 HTTP 服务对外提供

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Reactifact is a Python runtime for **typed, reactive agent graphs**. A `Flow`
> L28: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis
> L104: The same typed pipeline runs as a library, CLI, HTTP service, daemon or MCP

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-28"]
    y-axis "stars" 52 --> 84
    line [55, 54, 68, 69, 70, 82, 82]
```

2026-12-05 55 → 2026-12-28 82（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7b5d7d1a3e87` · [字段定义](../../DATASET.md)*
