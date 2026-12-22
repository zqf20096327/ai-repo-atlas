# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 的 ABAP 调试器脚本：记录每步变量并可回放追溯**

一个运行于 SAP GUI New Debugger 的调试器脚本，打开多窗口工作区同时展示当前程序的全部变量、结构、内表与对象实例；运行时记录每一步与每一次变量变更，支持向后回放、按条件搜索历史步骤、值溯源（Derivation/Formula）、SELECT 重放与调用图回放。不修改被调试代码，可单文件粘贴使用或经 abapGit 安装；通过第二个 MCP 脚本，AI 助手可驱动同一录制器并读取录制内容。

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

- 记录每步变量变更，支持向后回放与历史滑块定位
- 值溯源：Derivation/Formul追踪赋值链与表达式取值
- 搜索历史步骤并可作为条件监视点停止实时运行
- MCP 脚本允许 AI 助手步进调试器并读取录制

## 适用场景

- 分析深层嵌套结构与多个内表的取值变化
- 回溯'这个值是从哪里来的'与'哪个步骤字段变成 X'
- 将整段录制导出给外部 LLM 或工单
- 配合 VERTEX 让 AI agent 运行报表并解释录制结果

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
    x-axis ["2026-11-23", "2026-11-28", "2026-12-04", "2026-12-22"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-23 67 → 2026-12-22 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `de35558430df` · [字段定义](../../DATASET.md)*
