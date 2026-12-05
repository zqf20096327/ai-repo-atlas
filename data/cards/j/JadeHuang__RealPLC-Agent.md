# JadeHuang/RealPLC-Agent

⭐ 49 · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**连接 RealPLC AI 与 CODESYS/TIA 的本地验证组件**

运行在 Windows 本地的连接组件，负责在 RealPLC AI 与本机 PLC 开发环境（CODESYS V3.5、Siemens TIA Portal）之间建立链路：AI 生成 Structured Text/SCL 程序后，Agent 在本地工程副本或 Target Project 中完成导入、原生编译与诊断回传，并支持根据诊断继续修复与再次编译（Generate→Validate→Diagnose→Fix→Validate Again）。以 Windows x64 安装包发布，当前为公开测试版本，需本机已安装对应 IDE 及 Scripting/Openness 组件。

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

- 在真实 CODESYS/TIA 工程环境中完成 AI 生成程序的编译验证与诊断回传
- Generate → Validate → Diagnose → Fix → Validate Again 闭环流程
- 云端 AI 与本地工程环境分离，验证在本机执行
- 支持 CODESYS Scripting 缺失时的安装修复与 TIA Openness 多版本入口

## 适用场景

- 让 AI 生成的 PLC 程序在真实 IDE 中编译验证后再交付
- 在测试工程或 Target Project 中做多轮诊断与自动修复
- 隔离云端与本地工程数据，避免源码与密钥外泄

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L50: - 🤖 AI 生成 PLC Structured Text 程序

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 39 --> 50
    line [41, 40, 42, 43, 44, 45, 46, 47, 48, 49, 49]
```

2026-11-02 41 → 2026-12-05 49（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `503930f49f3a` · [字段定义](../../DATASET.md)*
