# 27painter/dsh-sw-cad

⭐ 35 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI Agent 驱动 AutoCAD/SolidWorks 并核验交付的 MCP 插件**

面向 dsh/Codex/Antigravity 的插件，封装两个 MCP server（AutoCAD 260 工具、SolidWorks 72 工具）与两个技能，使 Agent 能在 ISO 图纸上绘图、建模零件并导出 STEP。核心是 `dsh-sw-cad deliver` 命令：离线读回 DXF/DWG/PDF/STEP 与审查报告，输出 pass/fail 判定；半交付模式按公差、材料牌号、Ra 系列等标准表拒收越界值。上游项目经 PyPI/固定 commit 拉取，本仓库另编写 AutoCAD 技能、CLI 与两个补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AutoCAD MCP server 提供 260 个工具（搜索入口 + COM/无头 ezdxf）
- deliver 命令离线读回图纸与 STEP 并输出可核验判定
- 半交付模式按标准值表（公差/材料/表面处理/Ra）拒收越界值
- 同时提供 Codex、Antigravity、dsh 三种插件外壳及 npm/源码安装

## 适用场景

- 让 Codex/Antigravity 里的 Agent 按描述在 AutoCAD 画图并导出 PDF
- 用 SolidWorks 建模零件并导出 STEP
- 对 Agent 产出的图纸交付做离线核验与标准值检查

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L28: |`autocad` MCP server|260 tools (255 enabled in `full`) behind a search entry, COM or headless ezdxf|upstream U-C4N
> L32: |`dsh-sw-cad` CLI|install, doctor, where, serve, **deliver**, **mode**|**authored here**|

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 16 --> 36
    line [17, 19, 22, 23, 25, 26, 28, 29, 30, 31, 33, 34, 35]
```

2026-12-01 17 → 2026-12-31 35（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6408f23bb61d` · [字段定义](../../DATASET.md)*
