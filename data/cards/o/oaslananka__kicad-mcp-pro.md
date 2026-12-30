# oaslananka/kicad-mcp-pro

⭐ 335 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**面向 EDA 工程师的 KiCad MCP 服务器，接入 AI agent 处理原理图与 PCB 工作流**

一个 Model Context Protocol 服务器，将 AI agent 连接到 KiCad EDA 工作流：暴露原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出（Gerber）等工具、资源与提示。默认以只读的 default 配置档启动（25 个审阅工具），支持 build/release 等带人工把关的写模式与受控编辑；ERC/DRC 与导出调用 KiCad 自身引擎；信号完整性等工具为一阶估算。通过 uv/uvx、npm 或源码 bootstrap 安装，支持 stdio 与 Streamable HTTP 传输及本地浏览器 dashboard，Cloud 远程访问可选。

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

- 暴露 ERC/DRC、DFM、BOM、Gerber 导出等 KiCad 工作流 MCP 工具，写操作带人工把关
- 默认只读 default 配置档，progressive disclosure 分级（default/build/release/expert）
- 编辑前自动备份项目文件，保留最近 50 份副本与每日首个副本 30 天
- quickstart 自动检测本地 MCP 客户端并以只读模式配置

## 适用场景

- 让 AI agent 审阅 KiCad 项目的 ERC/DRC 与可制造性问题
- 在受控编辑与人工放行流程下修改原理图/PCB 并导出制造文件
- 分析 BOM 并查询元件目录（默认 JLCPCB，可配置 Nexar/DigiKey/Mouser）

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L79: |**Local IDE / CLI** (Cursor, Claude Desktop, VS Code, Claude Code, Codex, Gemini CLI)|`uv tool install kicad-mcp-p
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 242 --> 343
    line [250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324, 327, 329, 333, 335]
```

2026-12-01 250 → 2026-12-30 335（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `964a9fccf462` · [字段定义](../../DATASET.md)*
