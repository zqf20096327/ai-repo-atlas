# ysichov/ACE

⭐ 51 · ABAP · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ysichov/ACE) · 个人维护

**SAP GUI 上的 ABAP 静态代码分析与切片工具**

ACE 是运行在 SAP GUI 中的 ABAP 源码静态分析工具：解析源码生成调用树、Code Flow 顺序视图、静态调用图（Mermaid）、向后程序切片（数据依赖链）以及 McCabe/Halstead/可维护性指数指标。不执行也不修改被分析代码，仅需对象名与源码读取权限（S_DEVELOP 显示）。面向接手陌生系统的顾问、开发者、升级前做影响分析的评审者。依赖 NetWeaver 7.50+ 后端与 Windows 版 SAP GUI 前端；仓库已停止开发，功能迁移至 VERTEX。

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

- 向后程序切片：标记变量后构建数据依赖链，跨方法/FORM 边界追踪参数重命名
- 静态调用图与执行流 Mermaid 图（需可选 abapMermaid）
- McCabe/Halstead/可维护性指数指标与热点排序
- Skeleton 视图：一屏呈现结构、调用与数据库访问，便于向他人或 LLM 说明对象

## 适用场景

- 接手 6000 行遗留报表，不开调试器读懂调用结构
- 追踪某字段取值来源，替代 watchpoint
- 升级前对包级代码做影响分析
- 整理文档解释无人熟悉的旧系统

## 场景标签

 · 领域:开发工具/代码分析

## 证据(README 行号)

> L8: ACE is a SAP GUI tool that parses ABAP source statically and answers the questions you normally
> L28: |"I need to explain this object to a colleague or an LLM"|Copy 3000 lines of source|Skeleton view — structure, call
> L71: |**Frontend**|SAP GUI **for Windows** — the UI is built on GUI controls (ALV, ABAP editor control, HTML viewer, spl

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/ACE 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-12", "2026-12-18"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-11-19 49 → 2026-12-18 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c7d4fc3e37d4` · [字段定义](../../DATASET.md)*
