# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**给 SAP ABAP 开发者记录变量历史的调试器脚本**

运行于 SAP GUI New Debugger 的调试器脚本（ABAP 7.40+），打开多窗口工作区一次性展示当前程序的全部变量、结构、内表与对象实例，并逐步记录变量变更，支持向后回放、按条件搜索历史、值溯源（Derivation/Formula）、SELECT 重放与调用图重放。通过第二个 MCP 脚本允许 AI 助手驱动同一录制器；整个录制可导出为文本供外部 LLM 或工单使用。安装方式为粘贴单个脚本文件或经 abapGit，不在系统中创建对象。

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

- 记录每一步与每次变量变更，支持 Step back 与历史滑块回放
- Derivation/Formula 将值回溯到赋值链、调用与 SELECT
- MCP 脚本让 AI 助手步进调试器并读取录制
- 双击任意内表值弹出独立 ALV 窗口，无表数量限制

## 适用场景

- 回溯定位变量值在何时被改成错误值
- 并排查看多个内表与深层结构
- 把整段录制导出粘贴给外部 LLM 或工单分析
- 让 AI 助手运行报表并解释录制结果

## 场景标签

 · 领域:开发工具/调试

## 证据(README 行号)

> L8: Smart Debugger is a **debugger script** for the SAP GUI New Debugger. It opens its own multi-window
> L30: |**MCP**|A second script, `Z_SMART_DEBUGGER_MCP`, lets an AI assistant step the debugger and read the recording|
> L67: |**abapMermaid**|*Optional.* WegnerDan/abapMermaid, needed only for Debug History. Without it the button is not sho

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3736ba41b5fe` · [字段定义](../../DATASET.md)*
