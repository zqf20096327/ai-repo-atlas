# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**给 SAP ABAP 开发者的多窗口变量追踪与回放调试器脚本**

运行于 SAP GUI New Debugger 的调试脚本（Project ARIADNA），打开多窗口工作区一次展示当前程序的全部变量、结构、内表与对象实例，并在运行中记录每一步的变量变化，支持回退步进、按条件搜索历史步骤、追溯值的赋值链（Derivation/Formula）、SELECT 重放、调用图回放与覆盖率显示。不修改被调试代码，粘贴单个脚本即可使用，abapGit 安装为可选；通过第二脚本以 MCP 让 AI 助手驱动调试器并读取录制，整个录制可导出给外部 LLM。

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

- 记录每步变量变化，支持 Step back 与历史滑块回放
- Derivation/Formula 追溯值的赋值链并重放 SELECT
- 多内表并排 ALV 窗口与按条件搜索历史/条件监视点
- 通过 MCP 脚本供 AI 助手驱动调试器并读取录制

## 适用场景

- 分析深层结构与多个内表的取值
- 回退查找某个字段在何时变为某值
- 把整个执行录制导出给 LLM 或贴入工单
- 用 VERTEX 中的 AI agent 跑报告并解释录制结果

## 场景标签

 · 领域:开发工具/调试器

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `29da377d64a1` · [字段定义](../../DATASET.md)*
