# Tomsabay/abaqus_agent

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Tomsabay/abaqus_agent) · [官网](https://tomsabay.github.io/abaqus_agent/) · 个人维护 · 中文 README

**面向 Abaqus 工程师的 AI 仿真工作台：从 CAD/规格生成并校验真实求解**

围绕 Abaqus 的 AI 代理工作台：读取 .step/.stp CAD 或 YAML 规格方言，自动导入 Abaqus CAE、划分 C3D10 网格、求解并输出安全系数判定、独立交互式 3D 应力 HTML 与 Word 报告；提供多轮非收敛自愈、静默失败防火墙与自动修复、自主重量优化与 .inp 扫参；以 MCP 服务器接入 Cursor/Claude Code，使 AI 编码代理可调用求解、诊断、修复、diff 等工具。底层以 expect 校验块对几何、网格、装配、接触做拒收式检查，附带 41 项真实求解器验证门。运行依赖本机 Abaqus，另有浏览器版零安装 Playground。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- .step CAD + 一句话描述 → 本地 Abaqus 求解 + 安全系数判定 + 3D 应力 HTML + Word 报告
- 多轮非收敛自愈（*Cload→*Boundary→*Static, stabilize→*Controls 逐级升级）
- 7-trap 静默失败防火墙与一键 Auto-Fix，expect 校验块对几何/网格/装配/接触做拒收式检查
- MCP 服务器暴露 run_simulation_diff、diagnose_solver_logs 等 8 个工具供 Cursor/Claude Code 调用

## 适用场景

- 把 SolidWorks/UG/CATIA 的 CAD 零件直接送入自动 FEA 求解并出报告
- 让 AI 编码代理通过 MCP 具备运行与诊断 Abaqus 仿真的能力
- 诊断并修复不收敛的 .msg/.sta 求解日志
- 对已有 .inp 做参数扫掠与减重优化迭代

## 场景标签

`Agent 框架` `代码生成` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L15: > **Drop any `.step` CAD part from SolidWorks/UG/CATIA + one sentence → get a real local Abaqus C3D10 solve, Safety
> L51: Drop this into `.cursor/mcp.json` or Claude Desktop config to give your AI coding agent native Abaqus superpowers (

## 星数曲线

```mermaid
xychart-beta
    title "Tomsabay/abaqus_agent 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 32]
```

2026-11-20 29 → 2026-12-19 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `50141ca2b5b2` · [字段定义](../../DATASET.md)*
