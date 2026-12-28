# linxi27667/agent-eda-flow

⭐ 16 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/linxi27667/agent-eda-flow) · [官网](https://linxi27667.github.io/agent-eda-flow/) · 个人维护 · 中文 README

**面向嘉立创 EDA 用户的 AI Agent PCB 设计引擎**

面向嘉立创 EDA 专业版（.eprj3/.epro2）的离线硬件工程引擎：直接解析并事务写回工程目录，提供自动布局布线、16 套叠层 SI/PI 求解、10 门禁 DFM/EMC 审计、量产签核（Gerber/Drill/BOM/CPL 反向签核）、SPICE 网表导出、换脚与固件引脚交接等 CLI 能力，并内置 33 工具 stdio MCP Server 可挂载到各 AI Agent 客户端协同使用。零外部 Python/npm 运行时依赖，附 13 篇开源硬件手册与 4 套示例工程。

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

- 纯 Python 3.11+ 离线解析/写回 .eprj3 与 .epro2 工程，无运行时依赖
- 33 工具 stdio MCP Server，可挂载 Antigravity/Claude Code/Codex/Cursor
- auto-layout 一键布局布线、SI/PI 叠层求解与 10 门禁 DFM 审计
- 发厂制造包四源物理反向签核与 24 变异体基准

## 适用场景

- 让 AI Agent 通过 MCP 直接读写嘉立创 EDA 工程完成布局布线与审计
- 中小板一键自动布局布线并跑官方 DRC 签核
- 四层工业板做 EMC/DFM 红圈体检与量产前签核
- 导出 SPICE 网表做局部仿真并生成固件引脚契约交接文件

## 场景标签

 · 领域:硬件/EDA 工具

## 证据(README 行号)

> L12: **面向嘉立创 EDA 专业版（`.eprj3` / `.epro2`）的零依赖离线硬件工程引擎（`v0.8.0`）：集成 16 套嘉立创真实叠层 SI/PI 求解器、双引擎自动布局布线编译器、10 门禁红圈 DFM + 六重量产
> L123: |**`mcp`**（33 工具 JSON-RPC stdio）|直接挂载 Antigravity、Claude Code、Codex、Cursor 及嘉立创专用 Agent，实现多模型厂商同任务卡协同|

## 星数曲线

```mermaid
xychart-beta
    title "linxi27667/agent-eda-flow 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 17
    line [3, 6, 7, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-09 3 → 2026-12-28 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `26196707a387` · [字段定义](../../DATASET.md)*
