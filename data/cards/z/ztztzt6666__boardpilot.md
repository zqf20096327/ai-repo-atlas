# ztztzt6666/boardpilot

⭐ 12 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ztztzt6666/boardpilot) · 个人维护 · 中文 README

**面向嘉立创EDA专业版的硬件设计 Agent：需求到 Gerber 全链路**

BoardPilot 以「约束锁定 + 增量改版 + 闭环复验」方式驱动嘉立创EDA专业版：模型规划器把自然语言/结构化需求转成受 schema 约束的 spec，确定性引擎完成引脚读取、网络连接、PCB 布局布线、DRC 复验与制造文件导出；改版通过 constraints.lock.json 锁定设计意图、做影响面分析与受影响项复验，并生成 SHA-256 产物清单与独立验收报告。真实出板需本机嘉立创EDA专业版客户端（Windows），离线复验仅需 Python；面向参与嘉立创EDA AI 生态赛的硬件设计开发者和需要可复现 EDA 流程的工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型规划器 + 确定性引擎的 spec→工程→Gerber 全链路生成
- constraints.lock.json 约束锁与增量 ECO 影响面检测
- DRC/DFM 问题结构化回灌与第二轮独立复验的修复闭环
- 离线复验脚本、BoardBench 基准与多模型运行矩阵记录

## 适用场景

- 从自然语言需求生成嘉立创EDA原理图、PCB 与制造文件
- 改版时保留设计意图并分析变更影响面
- 为 EDA 自动化流程留存可复验证据与审计报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > 面向嘉立创EDA专业版的「约束锁定 + 增量改版 + 闭环复验」硬件设计 Agent。
> L9: BoardPilot 当前验证的是「受约束设计 spec → 可编辑嘉立创EDA工程」：模型规划器在矩阵中把案例说明转成受 schema 约束的 spec，确定性引擎完成引脚读取、网络连接、DRC 复验、PCB 导入和制造文件导出；
> L11: **项目定位**：BoardPilot 聚焦约束锁定、增量 ECO 和闭环复验，重点演示改版后如何保留设计意图、分析影响面并留下可复验证据；当前案例覆盖低频小型电路、嘉立创 EDA 工程生成和制造文件导出。

## 星数曲线

```mermaid
xychart-beta
    title "ztztzt6666/boardpilot 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 7 --> 14
    line [8, 12, 13, 12]
```

2026-12-14 8 → 2026-12-18 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ab67e21c9877` · [字段定义](../../DATASET.md)*
