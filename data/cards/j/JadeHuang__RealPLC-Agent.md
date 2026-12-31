# JadeHuang/RealPLC-Agent

⭐ 53 · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**给 PLC 工程师的 AI 程序本地验证与修复连接组件**

运行在 Windows 本地的工业软件连接组件，负责连接 RealPLC AI 与本机 CODESYS / TIA Portal 开发环境。核心流程为 Generate → Validate → Diagnose → Fix → Validate Again：AI 生成的 Structured Text / SCL 程序导入真实工程环境编译，诊断结果回传后由 AI 分析错误并继续修复。提供安装包（Windows x64，安装需管理员权限），依赖本机已安装 CODESYS V3.5 SP15+ 与官方 Scripting 组件、对应版本的 TIA Portal Openness；云端 AI 与本地工程环境分离，验证在工程副本或 Target Project 中执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Generate → Validate → Diagnose → Fix → Validate Again 的闭环验证流程
- 支持 CODESYS 与 TIA Portal 双 IDE，导入候选程序、原生编译并读取块级诊断
- 优先使用 Target Project 与工程副本，云端与本地工程环境分离
- 提供最近 30 天任务记录、日志轮转与 SHA-256 校验

## 适用场景

- 让 AI 生成的 PLC 程序先在 CODESYS 测试工程中编译验证
- 根据编译诊断让 AI 自动修复并再次编译复验
- 在不改动原始工程的前提下验证 TIA Portal SCL 程序

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: **RealPLC Agent** 是运行在 Windows 本地的工业软件连接组件。
> L18: 它负责连接 **RealPLC AI** 与本机 PLC 开发环境，让 AI 不仅能够生成 PLC 程序，还可以进一步进入真实工程环境进行验证。
> L118: **Generate → Validate → Diagnose → Fix → Validate Again**

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-31"]
    y-axis "stars" 45 --> 54
    line [46, 47, 48, 49, 50, 51, 52, 53]
```

2026-12-01 46 → 2026-12-31 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `931b14c63f6d` · [字段定义](../../DATASET.md)*
