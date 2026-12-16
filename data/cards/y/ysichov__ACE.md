# ysichov/ACE

⭐ 51 · ABAP · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ysichov/ACE) · 个人维护

**面向 ABAP 开发者的静态代码流与度量分析工具**

ACE 是运行在 SAP GUI 中的 ABAP 静态分析工具：解析源码生成调用流、反向程序切片（数据依赖链）、Mermaid 调用图，以及 McCabe/Halstead/可维护性指数度量，全程只读、不执行被分析代码。目标用户是接手陌生系统的顾问、开发者、升级前做影响分析的评审者。要求后端 NetWeaver 7.50+，前端仅支持 Windows 版 SAP GUI；图窗口需可选安装 abapMermaid。项目已迁移至 VERTEX，本仓库停止开发。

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

- 反向程序切片：标记变量即追踪跨方法/FORM 边界的数据依赖链
- 静态调用流与调用图以 Mermaid 图呈现，可点击回源码
- 按方法/FORM/模块输出 McCabe、Halstead、可维护性指数
- Skeleton 视图以单屏结构摘要输出对象，便于粘贴给 LLM 或同事

## 适用场景

- 接手无人熟悉的遗留 ABAP 程序时快速读懂调用结构
- 升级前对包级代码做影响分析
- 定位某字段取值来源而无需调试器与业务数据
- 整理对象结构摘要用于文档或交给 LLM 解读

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
    x-axis ["2026-11-17", "2026-11-20", "2026-12-12", "2026-12-16"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-11-17 49 → 2026-12-16 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `9f0a48b92391` · [字段定义](../../DATASET.md)*
