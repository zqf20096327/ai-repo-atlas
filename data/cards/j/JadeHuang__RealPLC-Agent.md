# JadeHuang/RealPLC-Agent

⭐ 51 · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**Windows 本地组件：让 AI 生成的 PLC 程序在 CODESYS/TIA 完成验证闭环**

RealPLC Agent 是运行在 Windows 本地的工业软件连接组件，负责连接 RealPLC AI 云端服务与本机 PLC 开发环境（CODESYS V3.5、Siemens TIA Portal Openness）。核心流程为 Generate → Validate → Diagnose → Fix → Validate Again：AI 生成 ST/SCL 程序后，Agent 在本机真实工程环境导入、原生编译并回传块级诊断，再导入修复候选重新编译。支持 Target Project 与工作副本隔离验证、多 TIA 实例 ProcessId 选择、Worker/CloudBridge 任务链路。通过官网或 GitHub Release 的 EXE 安装包分发（未签名），需管理员权限。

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

- Generate → Validate → Diagnose → Fix 闭环验证，编译诊断在同一 Run 内修复并复验
- 支持 CODESYS 与 TIA Portal Openness（传统 DLL 与 V21+ 模块化入口）
- Target Project 与 working-projects 工作副本机制，避免修改用户原始工程
- 云端 AI 与本地工程环境分离，验证在本机执行

## 适用场景

- 让 AI 生成的 PLC 程序先在 CODESYS/TIA 测试工程中编译验证再交付
- 通过 TIA Openness 自动化导入 SCL 源文件并读取块级编译诊断
- 在工程副本/Target Project 中做多轮 AI 修复闭环
- 排查 TIA/CODESYS 自动化验证失败与组件缺失问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L111: **Generate → Validate → Diagnose → Fix → Validate Again**

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 43 --> 52
    line [44, 45, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-20 44 → 2026-12-19 51（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c10f2396831f` · [字段定义](../../DATASET.md)*
