# BuFuuu/shiftgrid

⭐ 52 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**给渗透测试 agent 提供结构化工作流的 harness**

面向渗透测试场景的开源 agent harness：用户将 agent 指向 shiftGrid 的 API，agent 依据 workflow.json 提示引擎与清单在授权范围内执行测试。observations、notes.md 与 findings 列表记录全部动作，提供透明度与可追溯性，可在任意时刻切换 agent 或由人工继续测试。纯 Python 应用，无数据库与外部服务，本地运行绑定 127.0.0.1，API 与 Web UI 分端口分别供 agent 与人类操作者访问。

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

- workflow.json 作为提示引擎，可自行修改
- observations/notes/findings 提供全动作记录与追溯
- API 供 agent、Web UI 供人类操作者，同一后端
- 默认隔离权限：agent 不可创建/切换项目或设置 scope

## 适用场景

- 在有授权的渗透测试中让 agent 按清单推进测试
- 需要人工监督并保留测试过程可追溯记录的场景
- 切换不同 agent 或模型组合执行同一套测试工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: An open-source **harness** for agentic pentesting with human oversight. You point your agent (or agents) at shiftGr
> L40: - API for Agents : Web UI for humans -> same backend

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 45 --> 53
    line [46, 48, 50, 52, 52]
```

2026-12-13 46 → 2026-12-20 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `adc23e0c21d8` · [字段定义](../../DATASET.md)*
