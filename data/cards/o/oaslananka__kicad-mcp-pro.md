# oaslananka/kicad-mcp-pro

⭐ 304 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**把 AI agent 接入 KiCad 原理图与 PCB 工作流的 MCP server**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，暴露工具、资源与 prompt，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出。默认以只读 review 档启动 25 个工具，可切换 build（受控写入）、release（人工把关交付）与 expert/full 档位；ERC/DRC 与导出调用 KiCad 自身引擎，信号/电源完整性等工具为一阶闭式估算。支持 stdio 与 Streamable HTTP 传输，提供 uvx/npx 安装与浏览器 dashboard，可选 Cloud 远程接入。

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

- 25 个只读 review 工具起步的渐进披露档位（default/build/release/expert）
- ERC/DRC 与导出管线驱动 KiCad 自身引擎，写入编辑带人工把关
- stdio 与 Streamable HTTP 双传输，含本地浏览器 dashboard
- 遥测默认关闭，Cloud 远程为可选项且本地使用无需账号

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端读取和校验 KiCad 工程
- 在 PCB 设计流程中运行 ERC/DRC、DFM 与 BOM 分析
- 为制造准备生成 Gerber 等导出并做人工把关交付

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L79: |**Local IDE / CLI** (Cursor, Claude Desktop, VS Code, Claude Code, Codex, Gemini CLI)|`uv tool install kicad-mcp-p

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 214 --> 311
    line [222, 223, 225, 227, 229, 230, 232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303]
```

2026-11-17 222 → 2026-12-16 303（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b21e0b47f164` · [字段定义](../../DATASET.md)*
