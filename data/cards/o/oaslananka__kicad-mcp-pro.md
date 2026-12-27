# oaslananka/kicad-mcp-pro

⭐ 333 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**让 AI agent 驱动 KiCad 原理图与 PCB 设计流程的 MCP server**

KiCad MCP Pro 是面向 KiCad EDA 工作流的 Model Context Protocol 服务器，向 MCP 客户端暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出。服务器默认以只读 review 档启动（25 个工具），可切换 build（受控编辑）、release（人工门禁交接）与 expert/full 档；ERC/DRC 与导出管线调用 KiCad 自身引擎，信号完整性等工具为一阶闭式估算（约 5–10% 精度）。通过 PyPI/npm 分发，支持 stdio 与 Streamable HTTP 传输，可选 Cloud 远程接入，遥测默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认 25 个只读工具的渐进式披露档案，支持 build/release/expert 分级
- ERC/DRC 与 Gerber 导出驱动 KiCad 自身引擎，编辑前自动备份（保留最近 50 份）
- stdio 与 Streamable HTTP 双传输，浏览器 dashboard 与 CLI（setup/doctor/undo）
- capability-parity 矩阵公开声明可驱动的 KiCad 编程面比例（76.6%）

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端读取与修改 KiCad 工程
- 打样前运行 ERC/DRC、DFM 检查并导出 BOM 与 Gerber
- 通过 Cloud 远程在 Web/移动端 AI 中查看本地 KiCad 项目

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L5:  Drive KiCad schematic, PCB, DRC/ERC, DFM, and manufacturing review from any MCP-capable AI agent.
> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 236 --> 337
    line [245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324, 327, 329, 329]
```

2026-11-28 245 → 2026-12-27 329（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3a436d93595b` · [字段定义](../../DATASET.md)*
