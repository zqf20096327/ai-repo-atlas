# bzdvdn/reactifact

⭐ 68 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/bzdvdn/reactifact) · [官网](https://bzdvdn.github.io/reactifact/) · 个人维护

**Python 反应式 agent 运行时：以类型化 artifact 为状态，内置可审计回放**

Python 库形式的 agent 运行时：用户声明类型化 artifact 与 @step，运行时依据状态推导执行路径，无需手工连线图。每个派生 artifact 记录来源与 context hash，支持确定性 replay。契约校验、场景测试、数据集 eval、trace 与回放内置同一运行时；CLI 提供 check、trace、demo 等命令。同一 pipeline 可作为库、CLI、HTTP 服务、daemon 或 MCP 工具运行；核心仅 3 个依赖（pydantic、httpx、python-dotenv），Python 3.11+，测试与 demo 不需 API key。定位非托管平台、非分布式任务队列。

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

- 类型化、版本化 artifact 驱动执行，runtime 自动推导路径，无需 StateGraph 连线
- 每次运行可确定性 replay，答案携带 context hash 与 provenance 链接
- 契约、场景、eval、trace、回放内置同一运行时
- 同一 pipeline 提供 CLI/HTTP/daemon/MCP 四种运行面

## 适用场景

- 跨多来源（文档、表格、网页）的知识助手，答案引用来源且可复现
- 多步骤 agent 组合搜索、验证、计算、人工审批等能力
- 团队需要审计与回归门禁的 agent 交付流程

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agents that can prove their answers.** reactifact is a Python runtime for
> L22: > **Is:** a Python library (3 core deps) · single-process · typed, versioned artifacts with provenance · determinis
> L211: |Traditional agent (LangGraph / CrewAI / LangChain)|reactifact|

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/reactifact 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16"]
    y-axis "stars" 53 --> 69
    line [55, 54, 68, 68]
```

2026-12-05 55 → 2026-12-16 68（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a1e4099782ea` · [字段定义](../../DATASET.md)*
