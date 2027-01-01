# clay-good/anvilate

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/clay-good/anvilate) · 个人维护

**本地机械工程检查工具：经 MCP 供 AI agent 调用出 STEP/DXF**

Anvilate 是本地运行的机械工程筛查与绘图工具：对板、支架、法兰、轴、齿轮副等零件执行弯曲、挠度、屈曲、疲劳等解析检查，每项结论标注来源条款；生成四视图图样、单页 HTML 报告与 STEP/DXF/3MF/IFC 文件，供 SolidWorks、CATIA、NX 等 CAD 使用。通过 MCP server 接入 Claude Code、Codex 等 agent，由 agent 写 spec 后调用；也可脱离 agent 直接以 YAML spec 与 Python API 运行。自身不含语言模型、不联网。当前为 pre-alpha（v0.0.1），FEA 与语义 PMI 仍在开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 解析筛查库：260 个闭式模块、2,103 个公开符号、12,081 个测试
- 每项检查标注来源条款，未运行的检查记为 not evaluated 不计通过
- 生成 STEP/DXF/3MF/QIF/IFC 导出，仅在校验通过时写出否则标 UNVALIDATED
- MCP server 一行接入 Claude Code / OpenAI Codex，无需账号或 API key

## 适用场景

- 让 AI agent 用自然语言生成并校验机械零件的 STEP 文件
- 对 lifting lug、底板等结构件做带出处的强度筛查记分卡
- 测量已有 STEP/DXF/STL/3MF 文件的精确尺寸
- 打印一张含四视图与全部检查结果的 HTML 零件表

## 场景标签

 · 领域:机械工程/CAD 工具

## 证据(README 行号)

> L5: Anvilate runs the engineering checks you'd otherwise do by hand in a spreadsheet — bending, deflection, buckling, re
> L25: claude mcp add anvilate -- "$(which anvilate-mcp)"   # Claude Code
> L84: You can also use it with no agent at all: write the spec yourself and run the commands

## 星数曲线

```mermaid
xychart-beta
    title "clay-good/anvilate 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `13e5bef06a68` · [字段定义](../../DATASET.md)*
