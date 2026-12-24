# salitronic/eda-agent

⭐ 527 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**让 AI 实时操控 Altium Designer 等电路设计软件的 MCP 服务器**

一个 MCP 服务器，让 AI（或任何 MCP 兼容客户端）与正在运行的 Altium Designer 会话交互，KiCad 与 EasyEDA Pro 为可选后端。通过 Altium 脚本引擎内的 DelphiScript 轮询循环与 Python 端的文件 IPC 保持持久连接，直接读取并就地修改当前打开的设计。约 650 个工具覆盖原理图、PCB、封装库、项目管理、设计审查、lint 审计、SPICE 仿真等；项目标注为实验性，部分工具可能使 Altium 脚本引擎崩溃。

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

- 约 650 个工具，覆盖原理图、PCB、库、项目与设计 agent 操作
- DelphiScript 轮询循环 + 文件 IPC 的持久实时连接
- design_lint_report 单次 IPC 执行 31 项审计检查
- 内置仪表盘：Altium 内状态窗口与本地网页审查面板

## 适用场景

- 从文字规格生成原理图与 PCB 并导出制造文件
- 对话式设计审查与引导式重构当前打开的工程
- 批量放置/修改图元并查询网络连接关系

## 场景标签

 · 领域:电子设计自动化（EDA）工具集成

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L39: - `eda-agent` (Python, launched by your MCP client) sends commands via file-based IPC

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 381 --> 531
    line [393, 401, 405, 406, 411, 418, 422, 429, 435, 441, 447, 454, 458, 468, 470, 475, 477, 479, 483, 487, 494, 498, 500, 505, 511, 516, 519]
```

2026-11-25 393 → 2026-12-24 519（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c923f28bb151` · [字段定义](../../DATASET.md)*
