# 27painter/dsh-sw-cad

⭐ 35 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI agent 驱动 AutoCAD/SolidWorks 并核验交付的插件**

一个可安装到 dsh/Codex/Antigravity 的插件包，内含两个 MCP server（AutoCAD 260 个工具、SolidWorks 72 个工具）与两个 skill，使 agent 能在 ISO 图纸上绘图、建模、导出 STEP，并将结果读回核验。核心机制是 `dsh-sw-cad deliver` 离线检查器：对 DXF/DWG/PDF/STEP/审阅报告做验证，半交付模式按标准表（公差配合、材料牌号、Ra 系列）拒绝超表数值。上游 MCP server 从 PyPI/克隆以固定版本获取，本仓库不内嵌上游代码。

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

- AutoCAD MCP server 提供 260 个工具（full 模式启用 255 个），经搜索入口调用
- deliver 离线核验 DXF/DWG/PDF/STEP 与审阅报告，输出 pass/fail 判定与 delivery.json
- 半交付模式按标准值表校验公差、材料等级与表面处理
- 同时提供 Codex、Antigravity、dsh 三种插件外壳及任意 MCP client 可用的 stdio server

## 适用场景

- 用自然语言让 agent 在 AutoCAD 画带标题栏的图纸并导出 PDF
- 在 SolidWorks 中由 agent 建模法兰类零件并导出 STEP
- 交付前离线核验图纸/模型文件是否符合标准表数值
- 在无 CAD 软件的机器上单独运行 deliver 检查交付文件

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L28: |`autocad` MCP server|260 tools (255 enabled in `full`) behind a search entry, COM or headless ezdxf|upstream U-C4N
> L152: dsh, Codex, and Antigravity are not required. Both are ordinary stdio MCP servers, so any client that takes an

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 21 --> 36
    line [22, 23, 25, 26, 28, 29, 30, 31, 33, 34, 35, 35]
```

2026-12-03 22 → 2027-01-02 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `68201c3c3ca2` · [字段定义](../../DATASET.md)*
