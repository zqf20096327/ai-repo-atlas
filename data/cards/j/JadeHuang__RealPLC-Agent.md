# JadeHuang/RealPLC-Agent

⭐ 52 · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**让 RealPLC AI 生成的 PLC 程序在本地 CODESYS/TIA 中闭环验证**

运行于 Windows 本地的工业软件连接组件，负责在 RealPLC AI 与本机 PLC 开发环境（CODESYS、Siemens TIA Portal）之间建立连接，实现 Generate → Validate → Diagnose → Fix → Validate Again 闭环：AI 生成 ST/SCL 程序后导入真实工程编译，读取块级诊断并支持修复后复验。云端 AI 与本地工程环境分离，验证在本机执行，支持 Target Project / 工程副本避免改动原始工程。以 Windows x64 安装包分发，需本机已装 CODESYS V3.5 SP15+ 或对应版本 TIA Portal。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 RealPLC AI 与本地 CODESYS / TIA Portal 完成编译验证与诊断回传
- 支持 TIA Target Project、工程副本与工作副本写回审批
- CODESYS Scripting 缺失时可从 Agent 内直接安装或修复
- 本地任务日志、30 天记录与 SHA-256 校验发布包

## 适用场景

- 让 AI 生成的 PLC 程序在真实 IDE 中编译验证后再交给工程师
- 在工程副本或 Target Project 中做多轮生成-诊断-修复循环
- 在 TIA Portal 中导入带中文注释的 SCL 源文件并读取块级诊断

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L111: **Generate → Validate → Diagnose → Fix → Validate Again**

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-27 46 → 2026-12-26 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e2e96bd930c2` · [字段定义](../../DATASET.md)*
