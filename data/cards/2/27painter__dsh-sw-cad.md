# 27painter/dsh-sw-cad

⭐ 33 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/27painter/dsh-sw-cad) · 个人维护 · 中文 README

**让 AI agent 驱动 AutoCAD/SolidWorks 并可验证交付结果的插件**

面向 dsh/Codex/Antigravity 三种 agent 宿主的插件：内含两个 MCP server（AutoCAD 260 个工具、SolidWorks 72 个工具，均经搜索入口调用）与两个技能，agent 可据此在 ISO 图纸上绘图、建模零件并导出 STEP。核心命令 dsh-sw-cad deliver 在离线状态下读回 DXF/DWG/PDF/STEP 交付物并给出通过/失败判定；半交付模式将配合公差、材料牌号、表面处理等值对照标准表校验。仅支持 Windows 10/11，经 COM 连接 CAD，安装时按固定版本拉取上游 PyPI 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 MCP server：AutoCAD 260 工具、SolidWorks 72 工具，stdio 协议可被任意 MCP 客户端调用
- deliver 命令离线读回交付文件并输出可核查的判定结果
- 半交付模式按标准值表（公差/材料/热处理/Ra 系列）拒绝越界数值
- 五种安装途径：Codex 插件、Antigravity 插件、dsh 插件、npm 全局、源码 checkout

## 适用场景

- 用自然语言描述零件，让 agent 在 AutoCAD 出图并导出 PDF
- 让 agent 在 SolidWorks 建模法兰并导出 STEP
- 对 agent 生成的 CAD 交付物做标准表校验与通过/失败判定
- 只有单套 CAD 或无 CAD 的机器上按需启用对应功能

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: A dsh / Codex / Antigravity plugin that lets an agent drive **AutoCAD and SolidWorks** for real: draw on an ISO she
> L28: |`autocad` MCP server|260 tools (255 enabled in `full`) behind a search entry, COM or headless ezdxf|upstream U-C4N
> L128: **Prerequisites:** Windows 10/11 with AutoCAD and/or SolidWorks, Python ≥ 3.11, and dsh, Codex, or Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "27painter/dsh-sw-cad 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 34
    line [17, 19, 22, 23, 25, 26, 28, 29, 30, 31, 33, 33]
```

2026-11-28 17 → 2026-12-27 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `559fa4c82f1c` · [字段定义](../../DATASET.md)*
