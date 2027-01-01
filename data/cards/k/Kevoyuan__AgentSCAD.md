# Kevoyuan/AgentSCAD

⭐ 51 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护

**将自然语言与工程图纸转为经几何验证的 OpenSCAD 模型的 CAD agent**

开源 CAD agent：从自然语言或带尺寸的工程图（PNG/JPEG/WebP）生成可编辑的 OpenSCAD 代码、STL/STEP 实体与 PNG 预览，并支持离线英语编辑已有 STEP 实体。每次修改后用独立几何证据验证输出，包括 HLR 投影绘图 diff、剖切叠加、双向布尔材料证明与装配检查。提供浏览器工作区、CLI、MCP 服务器与 TypeScript SDK；作者发布自建基准 CADGenBench 与装配验证基准，并声明基准运行为增量多提交运行而非盲测，结构有效不等于尺寸精度或可制造性。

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

- 文本与工程图到参数化 CAD：生成 OpenSCAD、STL 与 STEP
- 独立几何验证：HLR 绘图 diff、剖切 diff、双向布尔证明
- 离线自然语言 STEP 编辑（孔径、孔距、去孔、平面延伸）
- 浏览器工作区、CLI、MCP 服务器与 TypeScript SDK 多种使用方式

## 适用场景

- 用自然语言描述零件并生成可编辑的参数化 CAD 模型
- 导入带尺寸的工程图重建为 STEP 实体并核验投影一致性
- 离线用英语修改现有 STEP 零件的孔与几何特征
- 在编码 agent 中通过 MCP 服务器接入建模与验证工具

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L15: Describe a part or import a dimensioned engineering drawing locally to generate editable OpenSCAD, an STL/STEP soli
> L23: - **Text & drawing to parametric CAD** — Generate editable OpenSCAD, STL meshes and STEP solids from natural langua

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 24 --> 53
    line [26, 27, 28, 29, 30, 41, 49, 50, 51, 51]
```

2026-12-02 26 → 2027-01-01 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2fe176931924` · [字段定义](../../DATASET.md)*
