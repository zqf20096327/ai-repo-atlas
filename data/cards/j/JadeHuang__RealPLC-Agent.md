# JadeHuang/RealPLC-Agent

⭐ 51 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**给 PLC 工程师的本地组件：让 AI 程序在 CODESYS/TIA 完成验证闭环**

运行于 Windows 本地的连接组件，负责把 RealPLC AI 生成的 PLC Structured Text 程序接入本机 CODESYS 与 TIA Portal 工程，执行导入、原生编译、诊断回读与修复再编译，形成 Generate→Validate→Diagnose→Fix→Validate Again 流程。云端 AI 与本地工程环境分离，验证在工程副本或 Target Project 中进行；安装包未签名，作者建议先在测试工程上使用，完整 V18 通道回读与编译现场验收仍在进行中。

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

- Generate→Validate→Diagnose→Fix→Validate Again 闭环验证流程
- 连接本机 CODESYS V3.5 SP15+ 与 TIA Portal（含 V21+ 模块化 Openness）
- TIA Target Project / 工作副本验证，避免修改用户原始工程
- 提供安装包与 SHA-256 校验方式

## 适用场景

- AI 生成的 ST 程序导入 CODESYS 工程做编译验证与诊断回读
- 在 TIA Portal 工作副本中做 SCL Validation 与 Compile
- 让 AI 根据编译诊断继续修复候选程序并复验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L50: - 🤖 AI 生成 PLC Structured Text 程序
> L111: **Generate → Validate → Diagnose → Fix → Validate Again**

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-22"]
    y-axis "stars" 44 --> 52
    line [45, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-23 45 → 2026-12-22 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fa339888b2cb` · [字段定义](../../DATASET.md)*
