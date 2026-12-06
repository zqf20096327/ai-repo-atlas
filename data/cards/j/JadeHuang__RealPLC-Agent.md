# JadeHuang/RealPLC-Agent

⭐ 49 · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**给 PLC 工程师用 AI 在 CODESYS/TIA 里验证生成代码**

运行在 Windows 本地的连接组件，负责把云端 RealPLC AI 与本机 CODESYS / Siemens TIA Portal 工程环境接通：AI 生成 Structured Text 程序后，由本机环境执行导入、编译、诊断回传，并支持在同一流程中修复候选程序后再次编译，形成 Generate → Validate → Diagnose → Fix → Revalidate 闭环。通过安装包分发，需本机装有 CODESYS V3.5 SP15+ 与对应 TIA Portal Openness 组件，当前为公开测试版本，云端与本地工程环境保持分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CODESYS 工程闭环验证：导入 AI 生成的 ST 程序并回传真实编译诊断
- TIA Portal Openness 集成：Target Project 导入、SCL Validation/Compile、块级诊断
- 云端 AI 与本地工程环境分离，工程验证在本机执行
- CODESYS Scripting 缺失时可从 Agent 内安装或修复

## 适用场景

- 让 AI 生成的 PLC 程序在本机 CODESYS 工程中编译验证后再采用
- 在 TIA Portal Target Project 中做 SCL 导入与编译诊断
- 维护本地多套 TIA/CODESYS 版本的自动化验证环境

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L106: **Generate → Validate → Diagnose → Fix → Validate Again**

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 39 --> 50
    line [40, 42, 43, 44, 45, 46, 47, 48, 49, 49]
```

2026-11-06 40 → 2026-12-06 49（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `88994e25eeca` · [字段定义](../../DATASET.md)*
