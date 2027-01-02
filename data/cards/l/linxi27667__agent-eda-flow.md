# linxi27667/agent-eda-flow

⭐ 18 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/linxi27667/agent-eda-flow) · [官网](https://linxi27667.github.io/agent-eda-flow/) · 个人维护 · 中文 README

**让 AI Agent 操作嘉立创EDA的MCP硬件设计与验证平台**

面向 AI Agent 与嘉立创 EDA 专业版的 MCP 平台与 CLI，提供 45 个现役 MCP 工具与 50 个 CLI 命令，覆盖原理图构建、Agent 显式坐标画板、17 套叠层阻抗求解、实铜 LVS 验证、四阶签核、ngspice 仿真网表导出与模块契约检查；另提供 `.eext` 伴生扩展（17 套叠层一键灌入、DFM、丝印检查）。纯 Python 3.11+ 读写 `.eprj3`/`.epro2`，历史自动布局/布线求解器已移除。运行时需 Node.js 调用官方校验与 DRC 脚本。MIT 协议，附 4 套开源测试工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个现役 MCP 工具 + 50 个 CLI 命令覆盖画板、审计与签核
- RS-274X/Excellon 实铜矢量 LVS 与统一 PASS/FAIL/UNMEASURED 三态签核
- 纯 Python 直接读写 V4 `.eprj3`/`.epro2`（<0.5s）
- 嘉立创专业版 `.eext` 伴生扩展（17 套叠层与省费工作台）

## 适用场景

- 让 AI Agent 通过 MCP 自主绘制与修改嘉立创 EDA 工程
- 投板前对 PCB 做实铜 LVS、DRC 与四阶量产签核
- 对原理图切片导出 ngspice 网表做数值验收与容差扫描
- 生成红圈审计 SVG、iBOM 与改版 Diff 供团队复核

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **面向 AI Agent 与嘉立创 EDA 专业版（`.eprj3` / `.epro2`）的新一代 Agent 自主画板底座、物理验证 MCP 平台与专业版伴生扩展（协议基线 `v2.0.0` · `45` 现役 MCP 工具
> L146: |**`pinmux-check` / `client-verify` / `mcp-install`** (`v1.1.0`–`v1.2.0`)|**主控 PinMux 严苛自愈、嘉立创桌面原生 `pcb-drc` / 制板导

## 星数曲线

```mermaid
xychart-beta
    title "linxi27667/agent-eda-flow 星数(近 11 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 19
    line [3, 6, 7, 11, 12, 13, 14, 15, 16, 18, 18]
```

2026-12-09 3 → 2027-01-02 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `84f339867109` · [字段定义](../../DATASET.md)*
