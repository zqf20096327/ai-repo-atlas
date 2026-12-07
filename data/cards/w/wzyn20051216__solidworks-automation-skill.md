# wzyn20051216/solidworks-automation-skill

⭐ 3,034 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/wzyn20051216/solidworks-automation-skill) · 个人维护 · 中文 README

**让 Codex/Claude/Cursor 等 Agent 经 Skill/MCP 驱动桌面 CAD 并验证结果**

面向 Windows 桌面 CAD 自动化的 AI Skill 与 MCP 工具包：Agent 经自然语言下发任务，通过 COM 操作 SolidWorks/AutoCAD，产出 SLDPRT/工程图/STEP 等文件并附带执行证据。核心机制是 verification-first completion（工具调用成功不等于任务完成）、Backend Router 失败恢复、Capability Gap 结构化交还与结构化执行 Trace；含 43 个确定性可靠性场景基准。提供 Skill、MCP、CAD Studio 桌面版三个平级入口；原生建模需本机 SolidWorks 许可，非 Windows 仅开放格式能力。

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

- 三个平级入口（Skill/MCP/CAD Studio）共享 capabilities.yaml 能力清单
- 43 个 deterministic reliability scenarios 与验证分层（L1 离线回归到 L3 真机）
- 完整模式 72 个命名工具，默认发现模式仅暴露 3 个检索入口
- 无 SolidWorks 时经 OCCT 仍可写 STEP/STL/DXF 等开放格式

## 适用场景

- 用自然语言让 Agent 生成 SolidWorks 零件、装配与 GB/T 工程图
- 对 Agent 驱动的 CAD 任务做结果验证与执行追踪
- 无 SolidWorks 环境下经 OCCT 写 STEP/STL/OBJ 等开放格式文件
- DWG/DXF 二维绘图与制图检查报告生成

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 让 Codex、Claude、Cursor 等 Agent 通过自然语言调用真实 CAD 软件，并对执行结果进行验证与追踪。
> L23: User → Agent (Codex / Claude / Cursor) → Skill / MCP → Execution Core → CAD → Artifacts + Evidence
> L149: |自然语言 → 真实操作|Skill / MCP 接入真实 COM 与后端|

## 星数曲线

```mermaid
xychart-beta
    title "wzyn20051216/solidworks-automation-skill 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1285 --> 3193
    line [1444, 1873, 1932, 1962, 1997, 2045, 2080, 2105, 2137, 2160, 2194, 2215, 2235, 2254, 2278, 2370, 2707, 2757, 2787, 2810, 2831, 2872, 2931, 2960, 2987, 3010, 3034]
```

2026-11-07 1,444 → 2026-12-07 3,034（+1,590）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f3c6e3220366` · [字段定义](../../DATASET.md)*
