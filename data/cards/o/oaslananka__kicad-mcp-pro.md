# oaslananka/kicad-mcp-pro

⭐ 324 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**把 AI agent 接入 KiCad 原理图/PCB 流程的 MCP 服务器**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，向 MCP 客户端暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出。默认以 25 个只读工具的 bounded profile 启动，可切换 build/release 等写入与人审模式；ERC/DRC 与导出调用 KiCad 自身引擎，信号完整性等工具为一阶闭式估算（约 5–10% 精度）。经 PyPI/npm 分发，支持 stdio 与 Streamable HTTP 传输及本地浏览器面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向 MCP agent 暴露 KiCad 原理图/PCB/DRC/DFM/制造导出工具
- 渐进式披露 profile：默认 25 个只读工具，写入经人工门控
- stdio 与 Streamable HTTP 双传输，附带本地浏览器 dashboard
- ERC/DRC 与导出流水线驱动 KiCad 自身引擎

## 适用场景

- 在 Cursor/Claude Desktop 等 MCP 客户端中审查和操作 KiCad 工程
- 硬件设计评审前跑 ERC/DRC 与 DFM 第一遍检查
- 导出 Gerber 等制造物料前做 BOM 与可制造性分析

## 场景标签

 · 领域:EDA 工具/AI agent 基础设施

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 
> L240: KiCad MCP Pro supports `stdio` and Streamable HTTP. Streamable HTTP is served at

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 224 --> 333
    line [233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324]
```

2026-11-25 233 → 2026-12-24 324（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `93dd0f4b7a5a` · [字段定义](../../DATASET.md)*
