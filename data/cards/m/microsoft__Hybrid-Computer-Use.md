# microsoft/Hybrid-Computer-Use

⭐ 112 · Go · MIT · 推送 2026-11-26 · [GitHub](https://github.com/microsoft/Hybrid-Computer-Use) · [官网](https://microsoft.github.io/Hybrid-Computer-Use/) · 组织维护

**为 coding agent 提供桌面操作 MCP 服务器的 Go 实现**

Microsoft Research 等发布的开源 MCP 服务器 computer-use：向 Codex、Claude Code、Gemini CLI、Grok Build 等 coding agent 暴露 AX 与 GUI 两个工具，使 agent 可通过无障碍树、截图和指针/键盘输入操作 Linux、macOS 与 Windows 桌面。发送输入前校验 AX 目标与窗口布局，桌面变化时拒绝过期动作。同一 Go 核心同时提供 CLI 与 Python SDK，共享每桌面一个 daemon。MIT 许可，需用 make 从源码构建，Go 1.22+，macOS 需 Swift 6.2+，Windows 侧为 C# .NET 8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AX 工具读取紧凑无障碍树并在单次调用内批量执行最多 64 个动作并返回 diff
- GUI 工具提供全桌截图、区域放大与批量指针/键盘输入
- 输入前校验活动目标与窗口布局，拒绝过期动作
- 同一 daemon 支持 MCP、CLI 与 Python SDK 三种入口

## 适用场景

- 让 coding agent 在真实桌面上完成 GUI 自动化任务
- 复现 OSWorld、Windows Agent Arena 等计算机使用基准评测
- 脱离 MCP 客户端用 CLI 或 Python SDK 做桌面自动化脚本

## 场景标签

`GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L20: **Hybrid Computer Use (HCU)** is an open-source Model Context Protocol (MCP)
> L75: One Go core implements the contract once. Coding agents call it over MCP;
> L204: Any MCP client can use it. The repository ships configurations for Codex,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Hybrid-Computer-Use 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 59 --> 116
    line [63, 64, 65, 66, 70, 73, 75, 76, 78, 81, 87, 89, 91, 96, 102, 104, 105, 106, 108, 112, 112]
```

2026-11-20 63 → 2026-12-19 112（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f079043d3209` · [字段定义](../../DATASET.md)*
