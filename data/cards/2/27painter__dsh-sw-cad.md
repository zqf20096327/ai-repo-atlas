# 27painter/dsh-sw-cad

⭐ 29 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI agent 驱动 AutoCAD/SolidWorks 出图并做交付核验的插件**

一个面向 dsh/Codex/Antigravity 的插件，封装两个 MCP server（AutoCAD 260 工具、SolidWorks 72 工具，均来自上游并固定版本）与两个技能，使 agent 能绘制 ISO 图纸、建模并导出 STEP。自研部分是 `deliver` 交付核验命令：离线读取 DXF/DWG/PDF/STEP 与评审报告，并按公差、材料、表面处理的数值表做半交付校验，不合格则非零退出。仅支持 Windows COM 路径，安装有 npm、插件市场、源码等五条路线。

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

- 两个 MCP server：AutoCAD 260 工具、SolidWorks 72 工具
- deliver 命令离线核验交付物并输出 pass/fail 判定
- 半交付模式按公差/材料/Ra 数值表拒绝越界值
- 五条安装路线，支持任意标准 stdio MCP 客户端接入

## 适用场景

- 用自然语言让 agent 在 AutoCAD 画图并导出 PDF
- 在 SolidWorks 中由 agent 建模法兰并导出 STEP
- 交付前核验图纸与 PDF 是否真实落在磁盘上
- 按标准数值表核验他人交付的配合与材料标注

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L33: |Codex plugin shell|`.codex-plugin/plugin.json`, `.mcp.json`, two lazy skills, and a read-only `SessionStart` prefl
> L152: dsh, Codex, and Antigravity are not required. Both are ordinary stdio MCP servers, so any client that takes an

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 14 --> 30
    line [15, 17, 19, 22, 23, 25, 26, 28, 29, 29]
```

2026-11-24 15 → 2026-12-23 29（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `90519be822af` · [字段定义](../../DATASET.md)*
