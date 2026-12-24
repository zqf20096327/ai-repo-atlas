# wzyn20051216/solidworks-automation-skill

⭐ 3,562 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wzyn20051216/solidworks-automation-skill) · 个人维护 · 中文 README

**让 Agent 用自然语言驱动桌面 CAD 自动化的 Skill/MCP 工具包**

面向 Codex、Claude、Cursor 等 Agent 客户端的 SolidWorks/AutoCAD 自动化工具集，提供 Skill、MCP、CAD Studio 桌面版三个平级入口，共用同一能力清单与脚本。核心机制是「验证优先完成」：工具调用成功不等于任务完成，执行结果经证据验证、失败恢复决策与结构化追踪后交付；附带 43 个确定性可靠性场景与 Golden Workflow 评测。限制：原生 SLDPRT/SLDDRW 依赖 Windows 10/11 与本机已许可安装的 SolidWorks COM，非 Windows 仅开放格式能力；试点能力需人工复核。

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

- Skill/MCP/CAD Studio 三个平级入口共用 capabilities.yaml 能力清单
- 验证优先交付：旧文件拒绝交付、证据不足转待复核、假完成检测
- 完整模式 72 个命名工具，默认发现模式仅暴露 3 个检索入口
- 无 SolidWorks 时可通过 OCCT 隔离进程写 STEP/BREP/STL/OBJ/GLB 等开放格式

## 适用场景

- 用自然语言让 Agent 生成 SolidWorks 零件与 GB/T 工程图并导出 PDF
- 为 MCP 客户端接入真实桌面 CAD 执行与结果验证
- 无 SolidWorks 环境下进行 STEP/STL 等开放格式建模

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 让 Codex、Claude、Cursor 等 Agent 通过自然语言调用真实 CAD 软件，并对执行结果进行验证与追踪。
> L25: User → Agent (Codex / Claude / Cursor) → Skill / MCP → Execution Core → CAD → Artifacts + Evidence
> L164: Skill / MCP

## 星数曲线

```mermaid
xychart-beta
    title "wzyn20051216/solidworks-automation-skill 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2254 --> 3651
    line [2370, 2707, 2757, 2787, 2810, 2831, 2872, 2931, 2960, 2987, 3010, 3034, 3072, 3136, 3164, 3179, 3193, 3221, 3278, 3308, 3362, 3389, 3407, 3426, 3461, 3501, 3535]
```

2026-11-25 2,370 → 2026-12-24 3,535（+1,165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2e69c15eb2de` · [字段定义](../../DATASET.md)*
