# ysichov/ACE

⭐ 51 · ABAP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ysichov/ACE) · 个人维护

**ABAP 静态代码分析工具：调用流与代码度量**

运行于 SAP GUI 的 ABAP 静态分析工具，解析源码但不执行、不修改被分析对象。提供调用流追踪、后向程序切片（数据依赖分析，跨方法/FORM 边界追踪变量取值）、Mermaid 调用图与 UML 类图、McCabe/Halstead/可维护性指数度量、骨架视图（便于向他人或 LLM 说明代码结构）。面向接手陌生系统的顾问、做影响分析的评审者。要求后端 NetWeaver 7.50+ 与 Windows 版 SAP GUI。项目已迁移至 VERTEX，本仓库停止开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后向程序切片：标记变量即生成其数据依赖链
- Code Flow 将多个 include/FORM/方法按执行顺序拼合为单一视图
- McCabe/Halstead/Maintainability Index 度量并按热点排序
- 只读设计：仅解析源码，不执行被分析对象

## 适用场景

- 接手陌生 ABAP 系统时快速理解调用关系
- 改动前评估影响范围与遗留代码风险
- 向同事或 LLM 解释一个复杂对象的结构

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L8: ACE is a SAP GUI tool that parses ABAP source statically and answers the questions you normally
> L28: |"I need to explain this object to a colleague or an LLM"|Copy 3000 lines of source|Skeleton view — structure, call
> L180: |**History**|Opens a saved Smart Debugger session or SAP-GUI-MCP run for local replay|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/ACE 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-25 50 → 2026-12-24 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `024296027fcb` · [字段定义](../../DATASET.md)*
