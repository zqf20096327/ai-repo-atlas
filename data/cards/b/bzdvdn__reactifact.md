# bzdvdn/reactifact

⭐ 55 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**给 Python 开发者的类型化响应式 agent 运行时：以 artifact 为状态、可审计可重放**

一个 Python 库形式的 agent 运行时（3 个核心依赖，无需 API key，可离线运行）：开发者声明类型化的 artifact 与 step，运行时根据已有 artifact 状态推导执行路径，无需手绘状态图。每个派生 artifact 链接到其输入，answer 携带 context hash，运行可确定性重放。契约、场景测试、数据集评测、trace 与重放内建于同一运行时；同一 pipeline 可作为库、CLI、HTTP 服务、daemon 或 MCP 工具运行。不含托管平台、分布式任务队列或预构建 agent 市场。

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

- 类型化 artifact 为状态，运行时自动推导执行路径，无需画图
- 每个派生 artifact 带出处链接，运行确定性重放并输出相同 context hash
- 契约、场景、数据集评测、trace、重放内建于单一运行时
- 同一 pipeline 四种运行面：CLI / HTTP(SSE/OpenAPI) / daemon / MCP

## 适用场景

- 构建跨多来源的知识助手，答案引用来源且可复现
- 编排不符合单一固定图的多步 agent（检索、验证、计算、审批）
- 为 agent 应用建立审计与回归门禁，纳入 CI 单条命令

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agents that can prove their answers.** reactifact is a Python runtime for
> L22: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis
> L211: |Traditional agent (LangGraph / CrewAI / LangChain)|reactifact|

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-05 55 → 2026-12-06 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b3e46f5e65d6` · [字段定义](../../DATASET.md)*
