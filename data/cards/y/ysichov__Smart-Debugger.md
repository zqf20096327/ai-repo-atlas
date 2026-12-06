# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 调试脚本：记录每步变量变化，支持回溯调试**

项目 ARIADNA（beta 0.9.600）是一个运行于 SAP GUI New Debugger 的调试脚本，不改被检代码。打开多窗口工作区，一次性展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步与每次变量变更，可向后回放执行。提供 Mermaid 调用图、控制结构图、各栈层执行覆盖率、双击即建 watchpoint、多内表并排 ALV 等功能。快照以增量存储，每 20 次变更做一次全量快照。AI 面板为可选项，依赖独立的 ABAP-AI-Code 项目，未配置时不显示。仓库已停止开发，项目迁移至 VERTEX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录每步与每次变量变更，支持 Step back 回溯调试
- 变量层级树一次展示全部 locals/globals/SY/CLASS-DATA/LDB
- Mermaid 调用图、控制结构图与全栈层代码覆盖率（需 abapMermaid）
- 粘贴单文件即用，abapGit 安装为可选

## 适用场景

- 分析深层结构与同时查看多个内表的调试
- 单步过头后不重启事务，向前回退找变量来源
- 查看哪些分支实际执行过的代码覆盖分析

## 场景标签

 · 领域:开发工具/调试器

## 证据(README 行号)

> L10: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L229: ## AI assistant (optional)
> L235: - Requires the separate **ABAP-AI-Code** project, which supplies the LLM client and the tool factory,

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-15", "2026-11-28", "2026-12-04", "2026-12-06"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-06 66 → 2026-12-06 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8bfd6bc1ed76` · [字段定义](../../DATASET.md)*
