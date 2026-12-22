# Kevoyuan/AgentSCAD

⭐ 49 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护

**面向设计者的文本/图纸生成 OpenSCAD 的 AI CAD agent**

开源 CAD agent：将自然语言描述或本地带尺寸的图纸导入，生成可编辑的 OpenSCAD、STL 网格与 PNG 预览，并支持本地编辑已有 STEP 实体。每次修改后重建几何并运行检查（尺寸、装配验证），失败时可请求自动修复（默认一次）。提供浏览器工作区与 CLI 两种形态，可通过 skills/MCP/SDK 供编码 agent 与 MCP 客户端调用。模型请求发往用户在 Settings 中配置的 provider；简单图元可本地运行，图纸生成与部分编辑需 vision 模型。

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

- 自然语言与带尺寸图纸生成 OpenSCAD、STL 与 PNG，并支持 STEP 本地编辑
- 几何检查与验证流程：尺寸校验、装配检查、一次自动修复尝试
- CLI、MCP server（modeling/verification/agent/core 等档位）与 TypeScript SDK 多种接入方式
- 内置功能装配基准（13 族 126 例）并提交外部 CADGenBench 评测

## 适用场景

- 用文字描述零件（如带孔安装板）直接生成可编辑的 OpenSCAD 模型
- 导入带尺寸的图纸或 STEP 实体，用英文指令修改孔径、间距等参数
- 将 CAD 工具通过 MCP/skills 提供给编码 agent 使用
- 生成后运行几何检查并按报告修复模型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L14: Describe a part or import a dimensioned drawing locally to generate editable OpenSCAD, an STL mesh and a PNG previe

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 24 --> 51
    line [26, 27, 28, 29, 30, 41, 49, 49]
```

2026-11-23 26 → 2026-12-22 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8c33d91a9b29` · [字段定义](../../DATASET.md)*
