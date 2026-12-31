# google/agents-cli-extensions

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google/agents-cli-extensions) · 组织维护

**为 agents-cli 提供接入 Claude/LangChain 等框架的扩展集合**

Google 维护的 agents-cli 扩展中央仓库：扩展通过覆盖或新增 agents-cli 命令，使脚手架、运行、评估、部署的 agent 开发生命周期能作用于 CLI 未内置的 agent 框架。目前提供 Claude Agent SDK 与 LangChain（含 LangGraph、Deep Agents）两个实验性扩展，支持项目级或全局（--global）安装、PyPI 源安装（锁定 wheel sha256），并提供 list/update/remove/info 等扩展管理命令。运行依赖 agents-cli v1.13.0 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过命令覆盖机制让 agents-cli 生命周期接入外部 agent 框架
- Claude 与 LangChain 两个扩展，均标注 Experimental
- PyPI 安装路径锁定 wheel sha256，不运行包内代码
- 提供项目级/全局两级作用域及扩展管理命令

## 适用场景

- 在 agents-cli 中统一脚手架、运行与部署 LangGraph 图
- 用 agents-cli 管理 Claude Agent SDK 构建的 agent
- 团队内为多个 agent 项目复用同一套 CLI 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: An extension overrides or adds `agents-cli` commands, so the agent development lifecycle (scaffold, run, evaluate, 
> L19: |Claude|Run Claude Agent SDK agents through the `agents-cli` lifecycle.|Experimental|
> L20: |LangChain|Run LangChain agents, LangGraph graphs, and Deep Agents through the `agents-cli` lifecycle.|Experimental

## 星数曲线

```mermaid
xychart-beta
    title "google/agents-cli-extensions 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 11, 12, 13, 14, 15, 15]
```

2026-12-01 10 → 2026-12-31 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6e68b5037b73` · [字段定义](../../DATASET.md)*
