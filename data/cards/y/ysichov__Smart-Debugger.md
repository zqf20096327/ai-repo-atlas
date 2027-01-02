# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI ABAP 调试脚本：记录每步变量并可回溯调试**

运行于 SAP GUI New Debugger 的 debugger script（Project ARIADNA），打开多窗口工作区一次性展示当前程序的全部变量、结构、内表与对象实例，并记录每一步的变量变更，支持向后步进、按条件搜索历史步骤、值来源追溯（Derivation/Formula）与 SELECT 重放。2.0 版新增 Flow 树、调用图回放与录制导出；另提供 MCP 脚本让 AI 助手驱动调试器。要求 SAP GUI 与 ABAP 7.40+，通过复制粘贴或 abapGit 安装。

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

- 记录每步变量变更，支持 Step back 与历史滑块回放
- Derivation/Formula 追溯值来源，SELECT 以录制值重放
- 多窗口同时查看多个内表（ALV），无数量限制
- MCP 脚本 Z_SMART_DEBUGGER_MCP 让 AI 助手读取并操作录制

## 适用场景

- 分析深层结构与嵌套对象属性而无需反复点开
- 步进过头后不重启事务，直接回退查看历史值
- 排查字段何时被改成某值并设条件监视点
- 导出整段录制文本发给外部 LLM 或工单

## 场景标签

 · 领域:开发工具/调试

## 证据(README 行号)

> L8: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L12: where it came from. An AI assistant can drive the same recorder over MCP.
> L30: |**MCP**|A second script, `Z_SMART_DEBUGGER_MCP`, lets an AI assistant step the debugger and read the recording|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-12-04 69 → 2027-01-02 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `48966ef5a4bb` · [字段定义](../../DATASET.md)*
