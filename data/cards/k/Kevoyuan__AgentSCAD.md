# Kevoyuan/AgentSCAD

⭐ 50 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护 · 中文 README

**CAD agent：把自然语言与图纸转为经验证的 OpenSCAD/STEP 工件**

开源 CAD agent，从自然语言描述或本地导入的尺寸图纸生成可编辑的 OpenSCAD 代码、STL 网格与 PNG 预览，并支持本地编辑已有 STEP 实体。核心机制：每次变更后本地重建几何并运行检查，通过 HLR 投影比对（drawing.diff）与双向 Boolean 求差证明验证结果，自动修复默认一次。提供浏览器工作区、CLI、SDK 与 MCP server（modeling/verification/cad-import 等profile），可从 coding agents 通过 skills 调用。运行依赖本地安装 OpenSCAD 与 Bun；托管 demo 不接受图纸/STEP 导入。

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

- 自然语言/图纸→OpenSCAD→STL+PNG，参数化重编译无需再次调用模型
- HLR 图纸 diff 与 Boolean 截面证明的几何验证机制
- CLI、SDK、MCP server 与 coding-agent skills 多种接入方式
- 离线 STEP 检查与英文编辑（默认关闭视觉回退）

## 适用场景

- 从带尺寸的工程图纸重建可编辑的 STEP 实体
- 用自然语言修改 STEP 实体的孔径、孔距等特征
- 让 coding agent 通过 skills/MCP 调用 CAD 工具
- 3D 打印前对网格做尺寸校验与装配检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L14: Describe a part or import a dimensioned drawing locally to generate editable OpenSCAD, an STL mesh and a PNG previe
> L110: - **PNG, JPEG or WebP** — Choose a vision model, add a hint about units or views and select **Build from drawing**

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 24 --> 52
    line [26, 27, 28, 29, 30, 41, 49, 50, 50]
```

2026-11-27 26 → 2026-12-26 50（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `af6aa417aa75` · [字段定义](../../DATASET.md)*
