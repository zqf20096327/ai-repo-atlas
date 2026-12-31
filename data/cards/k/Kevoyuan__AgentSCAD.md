# Kevoyuan/AgentSCAD

⭐ 51 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护

**CAD agent：把自然语言或工程图转为经验证的 OpenSCAD/STEP 模型**

开源 CAD agent，接收自然语言描述或带尺寸的工程图（PNG/JPEG/WebP），在本地生成可编辑的 OpenSCAD、STL 网格与 STEP 实体，并支持离线用英文编辑已有 STEP 实体（孔径、孔距、孔删除、平面延伸）。每次改动后输出独立几何验证证据：正交与剖切 HLR 投影 diff、双向布尔材料证明、装配检查。提供浏览器工作区、CLI、MCP 服务器与 TypeScript SDK；本地运行需 Node.js 22.22+、OpenSCAD 及模型 provider，自带 CADGenBench 基准与装配验证器（离线验证器无需模型 key）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/工程图到参数化 OpenSCAD、STL 与 STEP 生成
- 离线自然语言 STEP 编辑，附双向布尔材料证明
- HLR 投影 diff 与剖切 diff 等独立几何验证
- 浏览器工作区、CLI、MCP 服务器与 TypeScript SDK 多形态提供

## 适用场景

- 用一句话生成可编辑的参数化 CAD 零件并导出 STL/STEP
- 对已有 STEP 实体做离线自然语言修改（如缩孔径、改孔距）
- 导出前用 HLR diff 和装配检查核对几何证据
- 把 CAD 建模与验证接入编码 agent（MCP 服务器/CLI）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Describe a part or import a dimensioned engineering drawing locally to generate editable OpenSCAD, an STL/STEP soli
> L23: - **Text & drawing to parametric CAD** — Generate editable OpenSCAD, STL meshes and STEP solids from natural langua
> L26: - **Built for both humans and coding agents** — Use the browser workspace, CLI, MCP server (`modeling`, `verificati

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 24 --> 53
    line [26, 27, 28, 29, 30, 41, 49, 50, 51, 51]
```

2026-12-01 26 → 2026-12-31 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a35b5e2cdeb6` · [字段定义](../../DATASET.md)*
