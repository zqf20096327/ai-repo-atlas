# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI ABAP 调试器脚本：记录变量历史并支持回退调试**

运行在 SAP GUI New Debugger 的 Script 标签页中的调试器脚本，提供多窗口工作区，一次展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步的变量变更，支持时间轴回退、按变量/字段/单元格取值历史搜索、值来源推导链、SELECT 重放、调用图回放与代码覆盖率。可通过 MCP 让 AI 助手驱动同一记录器，另有 VERTEX/VS Code/Eclipse ADT 版本。复制粘贴单个 ABAP 文件即可使用，无需在系统中安装对象。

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

- 记录每步变量变更，支持回退执行与历史搜索
- Derivation/Formula 追踪值的赋值来源链，SELECT 按记录值重放
- 通过 Z_SMART_DEBUGGER_MCP 脚本让 AI 助手经 MCP 步进调试器并读取记录
- 整个记录可导出为文本，供外部 LLM 或工单使用

## 适用场景

- 排查 ABAP 深层结构与多内表的取值问题
- 回看已经过的执行步骤而不必重启事务
- 让 AI 助手运行报表并基于调试记录解释结果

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `df114edfdebb` · [字段定义](../../DATASET.md)*
