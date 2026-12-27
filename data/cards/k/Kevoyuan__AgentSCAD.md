# Kevoyuan/AgentSCAD

⭐ 51 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护 · 中文 README

**将自然语言描述转为经过几何校验的 OpenSCAD 模型的 CAD agent**

开源 CAD agent：从文本描述或本地导入的尺寸图纸生成可编辑的 OpenSCAD 源码、STL 网格与 PNG 预览，也可对已有 STEP 实体做英文编辑。每次更改后在本地执行生成的 OpenSCAD 代码、测量网格并运行校验（HLR 投影对比、布尔材料证明），支持自动修复尝试。提供浏览器工作台、独立 CLI、完整 CLI（含任务管理数据库）与 SDK/MCP 接入，可通过 skills 供 codex/claude 等编码 agent 调用。运行需 Node.js 22.22+、OpenSCAD 及所选模型 provider，完整 CLI 另需 Python 3、uv 与 Bun。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/图纸→OpenSCAD/STL/PNG 生成，支持 STEP 实体英文编辑
- 本地几何校验：HLR 投影 diff 与双向布尔材料证明（IoU/EdgeF1/Chamfer 指标）
- 浏览器工作台、独立 CLI、完整 CLI、SDK 与 MCP 多种接入方式
- 参数化 skill 复用与版本化测量报告

## 适用场景

- 用自然语言生成带孔安装板等参数化零件并导出 STL 打印
- 导入工程图纸重建为 STEP 并与原图做投影比对校验
- 让编码 agent 通过 skills/MCP 调用 CAD 工具自动执行重建与校验
- 离线测量与校验 STL 网格尺寸

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L14: Describe a part or import a dimensioned drawing locally to generate editable OpenSCAD, an STL mesh and a PNG previe
> L24: |Generate a part from text|Browser workspace|Node.js 22.22+, OpenSCAD and a model provider|

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-27"]
    y-axis "stars" 24 --> 52
    line [26, 27, 28, 29, 30, 41, 49, 50, 50]
```

2026-11-28 26 → 2026-12-27 50（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2127cf27c763` · [字段定义](../../DATASET.md)*
