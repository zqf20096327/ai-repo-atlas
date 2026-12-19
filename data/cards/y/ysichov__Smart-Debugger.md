# ysichov/Smart-Debugger

⭐ 69 · ABAP · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ysichov/Smart-Debugger) · 个人维护

**SAP GUI 的 ABAP 调试器脚本，记录并回放每步变量变化**

运行于 SAP GUI New Debugger 的调试器脚本（项目 ARIADNA），无需修改被调试代码。打开多窗口工作区，一次性展示当前程序的全部变量、结构、内表与对象实例；执行时记录每一步与每次变量变更，支持向后步进、按条件搜索历史、追溯值的赋值链与 SELECT 回放。2.0 新增 Flow 树、调用图回放、覆盖率、录制导出，以及经 MCP 让 AI 助手驱动调试器的第二个脚本。可选依赖 abapMermaid 与 SAP-GUI-MCP。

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
- Derivation/Formula 追溯值来源链，SELECT 用录制值重放
- 多内表 ALV 并排显示，对象属性按 public/private/protected 分组
- 经 MCP 脚本允许 AI 助手步进调试器并读取录制

## 适用场景

- 分析深嵌套结构与多个内表的取值过程
- 查找某字段在历史执行中何时被赋为某值
- 将完整录制导出为文本交给外部 LLM 或工单
- 在 VERTEX 中让 agent 运行报表并解释调试录制

## 场景标签

 · 领域:开发工具/调试器

## 证据(README 行号)

> L12: where it came from. An AI assistant can drive the same recorder over MCP.
> L64: |**SAP GUI**|Required. Smart Debugger is built on `CL_GUI_*` controls and runs inside the New Debugger|

## 星数曲线

```mermaid
xychart-beta
    title "ysichov/Smart-Debugger 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-04", "2026-12-19"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-20 67 → 2026-12-19 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa490ba081d5` · [字段定义](../../DATASET.md)*
