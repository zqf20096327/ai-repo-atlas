# BuFuuu/shiftgrid

⭐ 52 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**渗透测试 agent 的开源 harness：管工作流、清单与发现记录**

面向渗透测试的 agentic harness，带人工监督：用户把 agent 指向 shiftGRID 的 API，agent 按工作流与检查清单执行测试。通过 observations、notes.md 和 findings 列表记录动作，提供透明度与可追溯性，可随时切换 agent 或转为人工测试。纯 Python 本地应用，无数据库与外部服务，API 供 agent 使用、Web UI 供人工操作，双端口分离 agent 与操作者权限。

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

- workflow.json 作为可修改的 prompt 引擎，checklists 与 endpoint 列表防止漏测
- observations/notes/findings 提供动作记录与项目级长期记忆
- 本地运行绑定 127.0.0.1，agent 与操作者通过端口分离权限
- 提供 shiftgrid-agent 与 shiftgrid-manager 两个可选 skill

## 适用场景

- 让 AI agent 在授权范围内执行渗透测试流程
- 团队在人工监督下追踪 agent 测试过程与证据
- 通过自定义 workflow.json 适配自有测试清单

## 场景标签

`网络安全` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: An open-source **harness** for agentic pentesting with human oversight. You point your agent (or agents) at shiftGR
> L42: - API for Agents : Web UI for humans -> same backend

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 45 --> 53
    line [46, 48, 50, 52, 52]
```

2026-12-13 46 → 2026-12-21 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `48bc75357aa0` · [字段定义](../../DATASET.md)*
