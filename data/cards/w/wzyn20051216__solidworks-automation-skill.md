# wzyn20051216/solidworks-automation-skill

⭐ 3,389 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/wzyn20051216/solidworks-automation-skill) · 个人维护 · 中文 README

**让 Codex/Claude/Cursor 等 Agent 经 Skill/MCP 驱动桌面 CAD 并验证结果**

面向 Agent 客户端的桌面 CAD 自动化工具包，提供 Skill、MCP、CAD Studio 桌面版三个平级入口，共用同一能力清单（capabilities.yaml）。核心机制为 Verification-first completion：工具调用成功不视为任务完成，需经结果验证、失败恢复决策与结构化执行追踪后交付；能力缺失时结构化返回 CAPABILITY_GAP 交还 Agent 查证。附带 43 个确定性可靠性场景与分层验证边界。限制：原生 SLDPRT/SLDDRW 需 Windows 10/11 与本机已许可的 SolidWorks；真机验收仅维护者本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三入口（Skill/MCP/CAD Studio）共用同一 capabilities.yaml 能力清单
- Verification-first completion：结构化 Trace、失败恢复决策、假完成检测
- 完整模式 72 个命名工具，默认发现模式仅暴露 3 个检索入口
- 无 SolidWorks 时可通过 OCCT 隔离进程写入 STEP/BREP/STL/OBJ/GLB 等开放格式

## 适用场景

- 用自然语言让 Agent 生成 SolidWorks 零件、装配与 GB/T 工程图并导出 PDF
- DWG/DXF 二维绘图与制图检查（需 AutoCAD）
- 运动算例、FEA（CalculiX）编排与设计规则复核
- 无 SolidWorks 环境下生成 STEP/STL 等开放格式文件

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AI Skill + MCP toolkit for reliable desktop CAD automation.**
> L25: User → Agent (Codex / Claude / Cursor) → Skill / MCP → Execution Core → CAD → Artifacts + Evidence
> L135: 三者是**平级入口**，共用同一套能力清单（`capabilities.yaml`）、脚本与证据系统。安装后可用 `python scripts/cad_doctor.py` 做环境诊断；详细安装与 CLI 见 `docs/CA

## 星数曲线

```mermaid
xychart-beta
    title "wzyn20051216/solidworks-automation-skill 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2078 --> 3478
    line [2194, 2215, 2235, 2254, 2278, 2370, 2707, 2757, 2787, 2810, 2831, 2872, 2931, 2960, 2987, 3010, 3034, 3072, 3136, 3164, 3179, 3193, 3221, 3278, 3308, 3362]
```

2026-11-19 2,194 → 2026-12-18 3,362（+1,168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8b9855acece7` · [字段定义](../../DATASET.md)*
