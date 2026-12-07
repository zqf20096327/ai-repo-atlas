# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 的 ABAP 调试脚本：记录每步变量变化并支持回退调试**

运行于 SAP GUI New Debugger 的调试器脚本（Project ARIADNA），打开多窗口工作区一次性展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步与每次变量变更，可切换 Backward 模式向已执行的历史回退单步或回退到上一停止条件。提供表快照按增量存储、Mermaid 调用图（需可选 abapMermaid）、覆盖率高亮、监视点与流程树。安装方式为粘贴单个脚本文件或经 abapGit 部署，不改被检代码。注：该仓库已停止开发，项目迁至 VERTEX。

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

- 记录每步与每次变量变更，支持 Backward 回退调试（时间机器）
- 多窗口同时打开多个内表，双击变量即建监视点
- Mermaid 调用图、控制结构图与逐行执行覆盖率
- 粘贴单个脚本即用，不修改被检代码，无需系统内安装

## 适用场景

- 分析深层 ABAP 结构与对象实例而不必逐个展开
- 多个内表同时并排对比查看
- 单步走过头后回退到历史状态查找值的来源
- 查看哪些分支实际执行过（覆盖率）

## 场景标签

 · 领域:开发者工具/调试器

## 证据(README 行号)

> L10: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L84: |**Left**|AI panel — hidden until the `AI` button is pressed|
> L137: |`AI`, `AI Log`|See AI assistant. Hidden when no AI configuration is present|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-15", "2026-11-28", "2026-12-04", "2026-12-07"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-07 66 → 2026-12-07 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f587c4ed4df8` · [字段定义](../../DATASET.md)*
