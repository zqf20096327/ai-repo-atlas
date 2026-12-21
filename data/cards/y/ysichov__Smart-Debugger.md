# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 的 ABAP 调试器脚本：记录并回放每步变量变化**

Project ARIADNA 下的 SAP GUI New Debugger 脚本，打开多窗口工作区一次展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步与每次变量变更，支持向后步进、按值/字段/单元格搜索历史步骤、值来源（Derivation/Formula）追溯、SELECT 重放、调用图回放与代码覆盖率。另提供 MCP 脚本让 AI 助手驱动调试器并读取记录，整个记录可导出为文本供外部 LLM 或工单使用。要求 SAP GUI 与 ABAP 7.40+，无需在系统中安装对象（粘贴脚本即用，abapGit 为可选方式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录每步变量变更，支持向后步进与历史滑块
- Derivation/Formula 追溯值来源，SELECT 用记录值重放
- MCP 脚本 Z_SMART_DEBUGGER_MCP 供 AI 助手步进调试器并读取记录
- 录制可整体导出为文本，供外部 LLM 或工单使用

## 适用场景

- 排查深层结构与多内表同时调试的复杂 ABAP 程序
- 程序走过头后回退查看中间值而无需重启事务
- 追踪某字段在某一步变成某值的来源链
- 让 AI 助手运行报表并基于录制逐步解释结果

## 场景标签

 · 领域:开发工具/调试

## 证据(README 行号)

> L8: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L12: where it came from. An AI assistant can drive the same recorder over MCP.
> L30: |**MCP**|A second script, `Z_SMART_DEBUGGER_MCP`, lets an AI assistant step the debugger and read the recording|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-04", "2026-12-21"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-22 67 → 2026-12-21 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `016167caaa16` · [字段定义](../../DATASET.md)*
