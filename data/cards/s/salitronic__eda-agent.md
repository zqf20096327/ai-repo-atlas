# salitronic/eda-agent

⭐ 483 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**让 AI 驱动 Altium/KiCad/EasyEDA 实时会话的 MCP 服务器**

以 MCP 服务器形式提供的 EDA 自动化桥接工具：启动时选定后端（Altium Designer 为默认，KiCad 与 EasyEDA Pro 为可选后端），通过运行在 Altium 脚本引擎内的 DelphiScript 轮询循环与基于文件的 IPC，让 MCP 兼容客户端读取并就地修改当前打开的设计，用户可实时观看变更。提供约 650 个工具，覆盖原理图、PCB、元件库、项目操作、设计审查、lint 审计、SPICE 仿真流程与板级输出；自带 Altium 内状态窗口与本地 Web 审查仪表盘。README 标注为实验性，部分工具可能使 DelphiScript 引擎崩溃。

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

- 约 650 个工具覆盖原理图、PCB、库、项目与设计 agent 操作
- DelphiScript 轮询循环 + 文件 IPC，AI 就地修改当前打开的设计并实时可见
- 31 项检查的 design-lint 审计与 8-12 项读取合一的设计审查快照
- Altium 内状态窗口与 Web 仪表盘含 AI 权限开关与可执行的 issue 队列

## 适用场景

- 让 Claude Code 从一句规格描述完成原理图绘制与网表校验
- 对话式设计审查、引导式重构与 BOM 查询
- 批量放置/移动 PCB 对象并一键生成 Gerber、钻孔、BOM、贴装与 STEP 文件

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L39: - `eda-agent` (Python, launched by your MCP client) sends commands via file-based IPC

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 359 --> 494
    line [370, 373, 379, 382, 390, 392, 393, 401, 405, 406, 411, 418, 422, 429, 435, 441, 447, 454, 458, 468, 470, 475, 477, 479, 483]
```

2026-11-17 370 → 2026-12-16 483（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `901ad03c811c` · [字段定义](../../DATASET.md)*
