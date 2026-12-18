# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**给 SAP ABAP 开发者的记录式调试器，支持回放与 AI 助手**

一个 SAP GUI New Debugger 的调试脚本（Project ARIADNA），打开多窗口工作区同时显示当前程序的全部变量、结构、内表与对象实例，并记录每一步及每次变量变更，从而可向回步进、搜索历史值、追踪取值来源（Derivation/Formula）、重放 SELECT、在调用图上回放整次运行。不修改被检代码，单文件粘贴即用，abapGit 安装为可选。AI 部分通过 MCP 脚本让外部 AI 助手驱动调试器并读取录制，支持导出全部录制给外部 LLM。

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

- 记录每步与每次变量变更，支持 Step back 与历史滑块回放
- Derivation/Formula 追踪值来源链，Search 定位字段何时变为某值
- MCP 脚本（Z_SMART_DEBUGGER_MCP）让 AI 助手驱动调试器并读取录制
- 整段录制可导出为文本，供外部 LLM 或工单使用

## 适用场景

- 调试 ABAP 时同时查看多个内表与深层结构
- 步过一行后回退查看之前的变量值，不必重启事务
- 让 AI 助手运行报表并基于录制解释结果差异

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
    x-axis ["2026-11-19", "2026-11-28", "2026-12-04", "2026-12-18"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-19 67 → 2026-12-18 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `da47c61ba56a` · [字段定义](../../DATASET.md)*
