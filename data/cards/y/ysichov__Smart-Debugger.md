# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 的 ABAP 调试器脚本：记录每步变量变更，支持回退与 AI 驱动**

运行于 SAP GUI New Debugger 的调试器脚本（项目 ARIADNA），无需修改被调试代码。打开多窗口工作区一次性展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步的变量变更，支持向后步进、按变量/字段/行/单元格搜索取值时刻、追溯值的赋值链（Derivation/Formula）与 SELECT 重放，并可导出完整记录供外部 LLM 或工单使用。通过 MCP 脚本（Z_SMART_DEBUGGER_MCP）可让 AI 助手操控调试器并读取记录。另在 VERTEX（VS Code/Eclipse ADT）中可用。安装方式为直接粘贴脚本或 abapGit。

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

- 记录每步变量变更，支持向后步进与历史滑块回放
- Derivation/Formula 追溯值的赋值链，SELECT 以记录值重放
- MCP 脚本让 AI 助手驱动调试器并读取记录
- 多窗口展示变量树、内表 ALV 与调用图回放

## 适用场景

- 分析深层结构与多张内表的 ABAP 程序调试
- 回退查看程序已经过步骤中变量在过去的取值
- 让 AI 助手运行报表并通过 MCP 读取记录解释结果
- 导出执行记录给外部 LLM 或作为工单附件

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
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-26"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-27 67 → 2026-12-26 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ebca02982566` · [字段定义](../../DATASET.md)*
