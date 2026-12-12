# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-08 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI ABAP 调试器脚本：记录每步变量变更并支持回退调试**

运行于 SAP GUI New Debugger 的调试脚本，打开多窗口工作区一次性展示当前程序的全部变量、结构、内表与对象实例，并在运行时记录每一步与每次变量变更，支持向后步进回溯已执行的代码。提供变量层级树、多内表 ALV 窗口、双向 watchpoint、覆盖率标注、Mermaid 调用图与控制流图（需可选 abapMermaid）。左右面板含 AI 助手按钮，需另行配置；核心调试功能不依赖 AI。安装方式为直接粘贴单文件脚本或经 abapGit 安装。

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

- 记录每步变量变更，支持 Backward 模式单步回退
- 双击变量即建 watchpoint，可向前/向后跳转到停止条件
- 内表快照以增量加全量快照方式存储以控制内存
- 粘贴单个自包含脚本即可运行，无需向系统传输对象

## 适用场景

- 分析深层嵌套结构与多张内表的取值变化
- 调试时多走了一行，需要回退查看之前的变量值
- 排查某变量值在何时被哪个调用链写入
- 查看已执行分支的覆盖率与调用流程图

## 场景标签

 · 领域:开发工具/调试器

## 证据(README 行号)

> L10: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L84: |**Left**|AI panel — hidden until the `AI` button is pressed|
> L137: |`AI Run`, `AI Log`|See AI assistant. Hidden when no AI configuration is present|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-28", "2026-12-04", "2026-12-12"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 69]
```

2026-11-13 66 → 2026-12-12 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d93104a27199` · [字段定义](../../DATASET.md)*
