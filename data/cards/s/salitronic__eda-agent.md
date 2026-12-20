# salitronic/eda-agent

⭐ 500 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**MCP 服务器：让 AI 直接操控 Altium 等编辑中的 EDA 设计**

以 MCP 服务器形式提供，启动时在 Altium Designer（或可选 KiCad、EasyEDA Pro）内运行 DelphiScript 轮询循环，通过文件 IPC 与 Python 端通信，暴露约 650 个工具，覆盖原理图、PCB、元件库、项目操作、设计审查、31 项 lint 审计、SPICE 仿真流程、自动布局与拼板等。AI 读取当前打开的设计并就地修改，带 Altium 内状态窗口与本地 Web 审查仪表盘。声明为实验阶段，部分工具可能使 Altium 脚本引擎崩溃，建议先备份设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 650 个 Altium 工具，经持久 DelphiScript 桥接实时操控打开中的设计
- design_lint_report 单次 IPC 运行 31 项原理图/PCB 审计检查
- design_review_snapshot 将 8-12 项审查读取合并为一次调用
- 禁止 LLM 编造 datasheet 数值的 _datasheet_guidance 约束机制

## 适用场景

- 让 Claude Code 从文字规格直接生成原理图、布局并输出 Gerber
- 对话式设计审查与 BOM/网络查询
- 批量放置、修改 PCB 对象并执行 DRC/lint 审计

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L39: - `eda-agent` (Python, launched by your MCP client) sends commands via file-based IPC

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 379 --> 511
    line [390, 392, 393, 401, 405, 406, 411, 418, 422, 429, 435, 441, 447, 454, 458, 468, 470, 475, 477, 479, 483, 487, 494, 498, 500]
```

2026-11-21 390 → 2026-12-20 500（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cad5b7cebeb0` · [字段定义](../../DATASET.md)*
