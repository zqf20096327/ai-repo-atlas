# ThalesGroup/agilab

⭐ 25 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ThalesGroup/agilab) · [官网](https://thalesgroup.github.io/agilab) · 组织维护

**AI/ML 工程的可复现工作台：把 notebook 变成可验证应用**

AGILAB 将 notebook 与脚本转换为可执行、可移植的项目，通过稳定的 agi-core 运行时交接，可选 MLflow 跟踪，并支持本地与分布式执行。内置 notebook-to-app 自动构建流程：本地 agent 经配置的 provider 读取 notebook 并生成应用，构建前运行前置检查，构建后验证执行结果与导入工作流的一致性，失败的构建可从检查点恢复而无需再次调用 provider。构建凭据与 notebook 不上传公共 Space。面向需要可复现实验与证据链的 ML 工程场景。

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

- notebook-to-app 自动构建：前置检查、执行验证、工作流导入一致性校验
- 失败构建的检查点恢复，无需重复调用 provider
- 稳定的 agi-core 交接运行时，导出项目可独立运行
- 提供 MCP 入口 agilab-mcp 与 agent run 校验命令

## 适用场景

- 把探索性 notebook 转成可复现、可交接的应用
- 本地实验升级到分布式 worker 或集群执行前固化证据
- 通过 MCP 客户端接入 AGILAB 的 agent 工作流

## 场景标签

`工作流自动化` `MLOps` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L3: AGILAB is an anti-lock-in reproducibility workbench for AI/ML engineering.
> L218: The stable `agi-core` runtime is the smallest supported handoff surface:
> L224: For MCP clients, start `agilab-mcp` and call `agent_quickstart` first. It is

## 星数曲线

```mermaid
xychart-beta
    title "ThalesGroup/agilab 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-12", "2026-12-19"]
    y-axis "stars" 21 --> 26
    line [22, 23, 25, 25]
```

2026-11-20 22 → 2026-12-19 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0a14f7efa177` · [字段定义](../../DATASET.md)*
