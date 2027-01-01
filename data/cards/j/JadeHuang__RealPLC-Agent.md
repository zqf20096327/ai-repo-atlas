# JadeHuang/RealPLC-Agent

⭐ 53 · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/JadeHuang/RealPLC-Agent) · [官网](https://www.realplc.com) · 组织维护 · 中文 README

**Windows 本地桥接组件：让 RealPLC AI 生成的 PLC 程序在 CODESYS/TIA 中编译验证**

运行在 Windows 工程电脑上的连接组件，本仓库为官方安装包与文档发布仓库，产品实现源码未公开，采用 RealPLC 专有许可。作用：发现本机 CODESYS / TIA Portal，接收 RealPLC AI 生成的 ST/SCL 候选程序，在已授权的 IDE 或测试工程中执行编译验证，返回诊断供工程师分析和修复，形成生成—验证—诊断—修复闭环。强调工程身份与授权边界，不自动下装到真实 PLC。安装需 Windows x64 与管理员权限，候选版安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 发现本机 CODESYS / TIA Portal，建立项目与版本上下文
- 在实际授权 IDE 环境执行编译验证并返回真实诊断
- Generate→Validate→Diagnose→Fix→Rebuild 复验闭环
- 本地 HTTP/MCP 连接与配对码配对机制

## 适用场景

- 把 AI 生成的 PLC 候选程序送入本地 IDE 做真实编译验证
- 编译失败后的诊断分析与多轮修复复验
- 在测试工程或工程副本中安全试用 AI 辅助 PLC 编程

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L24: **RealPLC Agent** 是运行在 Windows 工程电脑上的连接组件，让 RealPLC AI 生成的 PLC 候选程序进入本地工程工具获取真实编译诊断。工程师掌握决策，AI 辅助分析和修复；原生工具验证不能用模型自
> L28: |连接|发现本机 CODESYS / TIA Portal，建立项目和版本上下文|
> L34: RealPLC AI  ── ST / SCL 候选 ──► RealPLC Agent

## 星数曲线

```mermaid
xychart-beta
    title "JadeHuang/RealPLC-Agent 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 46 --> 54
    line [47, 48, 49, 50, 51, 52, 53, 53]
```

2026-12-02 47 → 2027-01-01 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `77c474a8f350` · [字段定义](../../DATASET.md)*
