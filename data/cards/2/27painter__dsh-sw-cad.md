# 27painter/dsh-sw-cad

⭐ 33 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI agent 驱动 AutoCAD/SolidWorks 出图并做交付校验的 MCP 插件**

面向 dsh、Codex 与 Antigravity 的插件包，通过两个 MCP server（AutoCAD 260 工具、SolidWorks 72 工具）和两个 skill，使 agent 能在 ISO 图纸上绘图、建模零件并导出 STEP。核心机制是 `deliver` 命令：离线读取磁盘上的 DXF/DWG/PDF/STEP 与审查报告，输出可核查的 pass/fail 判定；另有半交付模式将公差、材料、表面处理对照标准表校验。上游 MCP server 以 PyPI 包和固定 commit 克隆方式获取，本仓库不自带上游代码。仅支持 Windows 与 COM。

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

- 两个 MCP server + 两个 skill + `deliver` 交付校验命令的组合
- deliver 离线读取文件核验，不启动 CAD，凭证据而非报告 status 出判定
- 提供 Codex、Antigravity、dsh 插件、npm 全局、源码五种安装路线
- 自建 autocad-mcp-pro skill：图层纪律、ISO 7200 标题栏、真实尺寸实体

## 适用场景

- 让 AI agent 在 AutoCAD 中按描述绘图并导出 PDF
- 让 agent 在 SolidWorks 中建模法兰并导出 STEP
- 交付前离线核查图纸/模型文件是否符合标准表数值

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L152: dsh, Codex, and Antigravity are not required. Both are ordinary stdio MCP servers, so any client that takes an
> L35: |`deliver` checker & value table|Offline verification for DXF/DWG/PDF/STEP/review reports and the half-delivery val

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 34
    line [17, 19, 22, 23, 25, 26, 28, 29, 30, 31, 33]
```

2026-11-27 17 → 2026-12-26 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `49405f2e2a49` · [字段定义](../../DATASET.md)*
