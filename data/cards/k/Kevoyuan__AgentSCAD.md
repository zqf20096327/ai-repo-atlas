# Kevoyuan/AgentSCAD

⭐ 49 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Kevoyuan/AgentSCAD) · [官网](https://agentscad.vercel.app) · 个人维护

**AI CAD agent：自然语言生成并验证 OpenSCAD 模型**

开源 CAD agent，将自然语言描述或本地导入的尺寸图纸转换为可编辑的 OpenSCAD 源码、STL 网格与 PNG 预览，并可本地编辑 STEP 实体。每次修改后重建几何并运行检查，支持自动修复（默认一次）与装配验证。提供浏览器工作区、CLI、MCP server 与 TypeScript SDK 四种形态；依赖 Bun 与 OpenSCAD，CAD 导入需本地 Python 环境（build123d/cadquery-ocp 等）。附自建功能装配基准与外部 CADGenBench 评分报告。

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

- 自然语言/图纸→OpenSCAD，本地执行生成 STL 与 PNG 预览
- 参数化重建无需再次调用模型；自动修复默认一次
- 几何检查器输出 PASS/FAIL/SKIP/ERROR/NOT_RUN 报告
- 以 CLI、MCP、SDK 与浏览器工作区多种方式接入

## 适用场景

- 用自然语言生成带尺寸检查的参数化零件
- 本地导入图纸或 STEP 文件做离线编辑与测量
- 在编码 agent 中复用 CAD 技能与工具链
- 对 STL 装配体按规格运行验证

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  An open-source CAD agent that designs, verifies, and iterates.
> L14: Describe a part or import a dimensioned drawing locally to generate editable OpenSCAD, an STL mesh and a PNG previe
> L44: 1. Open localhost:3000 → **Settings → Providers**. Choose a provider, enter a key if required, test the connection 

## 星数曲线

```mermaid
xychart-beta
    title "Kevoyuan/AgentSCAD 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 24 --> 51
    line [26, 27, 28, 29, 30, 41, 49, 49]
```

2026-11-20 26 → 2026-12-19 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `58e10a889652` · [字段定义](../../DATASET.md)*
