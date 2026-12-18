# BuFuuu/shiftgrid

⭐ 50 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**面向渗透测试的 agent 编排引擎，带人工监督与留痕**

以 Python 应用形式提供的 prompt 引擎：用户将 agent 指向其本地 API，agent 按预设 workflow.json 与 checklist 在授权范围内执行渗透测试；observations、notes.md 与 findings 列表记录过程与结论，提供证据核查以减少误报。前后端分离：API 面向 agent，Web UI 面向人类操作员，通过端口区分权限，默认绑定 127.0.0.1。无数据库、无外部服务，仅需若干 Python 依赖；workflows/checklists 与所用模型解耦，可替换。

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

- workflow.json + checklist 驱动 agent 执行渗透测试流程
- observations/notes/findings 三层记录，提供过程可追溯性
- API 面向 agent、Web UI 面向人类，端口隔离权限
- 证据核查机制用于减少误报

## 适用场景

- 在人工监督下让 agent 按专业 checklist 执行 web 渗透测试
- 追踪 agent 测试全过程与发现项，避免上下文膨胀
- 替换或扩展不同模型与 agent（如 scope 控制、reporter agent）

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: An open-source **prompt engine** for agentic pentesting with human oversight. You point your agent (or agents) at s
> L23: - API for Agents : Web UI for humans -> same backend

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 45 --> 51
    line [46, 48, 50, 50]
```

2026-12-13 46 → 2026-12-18 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `39bdc620512c` · [字段定义](../../DATASET.md)*
