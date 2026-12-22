# 27painter/dsh-sw-cad

⭐ 29 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI agent 驱动 AutoCAD/SolidWorks 绘图建模并校验交付的 MCP 插件**

一个可安装到 dsh、Codex 或 Antigravity 的插件，封装两个 stdio MCP server（AutoCAD 242 个工具、SolidWorks 66 个工具）与两个技能，使 agent 能按 ISO 图纸绘图、建模零件并导出 STEP/PDF。自有部分包括 AutoCAD 驱动技能、CLI（install/doctor/serve/deliver/mode）与交付检查：deliver 离线读取 DXF/DWG/PDF/STEP 与评审报告，并可按公差、材料、表面处理的数值表拒绝超差值（半交付模式）。上游 MCP server 从 PyPI 拉取或克隆并固定版本，本仓库不内嵌上游代码。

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

- 两个 MCP server：AutoCAD 242 工具（COM 或 headless ezdxf）、SolidWorks 66 工具（COM）
- deliver 命令离线核验交付文件，输出 pass/fail 与 delivery.json
- 半交付模式按标准数值表（公差、材料牌号、Ra 系列）校验
- 提供 Codex 插件、Antigravity 插件、dsh 插件、npm 全局、源码五条安装路线

## 适用场景

- 让 agent 在 AutoCAD 上按描述绘制带标题栏和尺寸的图纸并导出 PDF
- 让 agent 在 SolidWorks 中建模法兰类零件并导出 STEP
- 对 agent 产出的图纸与模型做交付前核验
- 无 CAD 的机器上单独校验 DXF/DWG/PDF/STEP 交付物

## 场景标签

 · 领域:CAD/工程设计自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L14: model a part, export STEP, and then **read the result back** and say whether it holds up. Two MCP servers,
> L152: dsh, Codex, and Antigravity are not required. Both are ordinary stdio MCP servers, so any client that takes an

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 14 --> 30
    line [15, 17, 19, 22, 23, 25, 26, 28, 29, 29]
```

2026-11-23 15 → 2026-12-22 29（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d7a088f81684` · [字段定义](../../DATASET.md)*
