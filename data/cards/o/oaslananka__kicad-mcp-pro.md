# oaslananka/kicad-mcp-pro

⭐ 274 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**连接 AI agent 与 KiCad 原理图/PCB 设计流程的 MCP 服务器**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，将原理图编辑、PCB 操作、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出以工具、资源和 prompt 形式暴露给 MCP 客户端。默认以 25 个只读评审工具的 default 配置启动，另提供 build（受控写入）、release（人工把关的制造交接）等配置档。ERC/DRC 与导出管线调用 KiCad 自身引擎；信号完整性等工具为闭式估算，README 声明其非签核替代。支持 stdio 与 Streamable HTTP 传输，经 PyPI/npm 分发，本地使用无需云账号。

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

- 暴露原理图、PCB、ERC/DRC、DFM、BOM 与制造导出工具给 MCP 客户端
- 渐进式工具配置档：default（25 只读）/ build / release / expert
- 支持 stdio 与 Streamable HTTP 传输及本地浏览器 dashboard
- 内建 KiCad 能力覆盖率矩阵（当前报告 76.6%）与 capability_parity 工具

## 适用场景

- 在 Cursor、Claude Code 等 IDE/CLI 中让 AI agent 读取和校验 KiCad 工程
- BOM 分析与元器件目录检索（默认 JLCPCB，可配 Nexar/DigiKey/Mouser）
- 带人工把关的制造交付与 Gerber 导出流程
- 通过本地浏览器 dashboard 查看 PCB 工程

## 场景标签

 · 领域:EDA 自动化/开发者工具

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L79: |**Local IDE / CLI** (Cursor, Claude Desktop, VS Code, Claude Code, Codex, Gemini CLI)|`uv tool install kicad-mcp-p

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 137 --> 286
    line [149, 188, 205, 208, 212, 215, 220, 222, 223, 225, 227, 229, 230, 232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274]
```

2026-11-07 149 → 2026-12-07 274（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b6787498bbe3` · [字段定义](../../DATASET.md)*
