# Ssbullock/kicad-pilot

⭐ 97 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ssbullock/kicad-pilot) · 个人维护

**给 KiCad 用户的 AI 辅助 PCB/原理图设计插件与 MCP 工具集**

面向 KiCad 9/10 的工程插件与 MCP server：提供内嵌于 PCB 与原理图编辑器的 AI Chat 面板、Tab Assist 键盘交互（元件放置、布线预览与通道复制），以及 55 个 MCP 工具（放置、布线、阻抗分析、地孔缝合、检查点回滚、JLCPCB 导出、原理图同步等）。后端支持 BYOK API（Gemini/Anthropic/OpenAI/OpenRouter/TrustedRouter）或 Claude Code、Cursor、Codex、Antigravity 等 CLI agent。所有编辑经 IPC API 在内存中进行，Accept/Reject 逐条审核。需 KiCad 9/10、Python 3.10+ 与至少一个 AI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个 MCP 工具经 KiCad 9/10 IPC API 操作 PCB 与原理图，默认零 SWIG 依赖
- 内嵌 AI Chat 面板，逐条 Accept/Reject 的变更 diff 审核与原理图暂存写入
- Rust 预编译 wheel 的 A* 与差分对自动布线（可选 KiCadRoutingTools）
- Plan Mode 全板 floorplanning 与多通道 Stamp-and-Chain 复制

## 适用场景

- 在 KiCad 里用自然语言移动元件簇并逐条审核布线改动
- 把 KiCad 作为 MCP server 接入 Claude Code/Cursor 等 agent 工作流
- PCB 多通道布局的手工复制替代操作
- 批量 MCU 引脚交换并预览原理图 diff

## 场景标签

 · 领域:EDA/硬件工程

## 证据(README 行号)

> L5: Plug KiCad directly into **Claude Code**, **Cursor**, **OpenAI Codex**, **Antigravity**, or **Direct API (BYOK)** (G
> L59: - **Pure KiCad IPC MCP Server (`--mcp-only` = Zero SWIG):** `mcp_server.py` and all **55 consolidated tools** run p
> L76: - **KiCad 9.0 or 10.0** with IPC API enabled (`Preferences -> Plugins -> [x] Enable KiCad API`)

## 星数曲线

```mermaid
xychart-beta
    title "Ssbullock/kicad-pilot 星数(近 14 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 100
    line [55, 57, 66, 70, 73, 80, 81, 84, 87, 88, 90, 93, 96, 96]
```

2026-12-13 55 → 2027-01-02 96（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f58f1331d5e9` · [字段定义](../../DATASET.md)*
