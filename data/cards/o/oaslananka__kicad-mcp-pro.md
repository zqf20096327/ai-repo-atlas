# oaslananka/kicad-mcp-pro

⭐ 327 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**把 AI agent 连接到 KiCad 原理图/PCB 工作流的 MCP 服务器**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出。默认以 bounded profile 启动（25 个只读工具），提供 build 写入模式与 release 人工把关模式；ERC/DRC 与导出调用 KiCad 自身引擎，信号完整性等工具为一阶闭式估算。支持 stdio 与 Streamable HTTP 传输，可经 uv 安装 CLI 或 npm 包装运行，遥测默认关闭。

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

- MCP 服务器暴露 KiCad 原理图/PCB/校验/DFM/制造导出工具
- 分级 profile：默认 25 个只读工具，build/release/expert 分级开放
- 每次编辑前自动备份项目文件，支持 cloud undo 回退
- 支持 stdio 与 Streamable HTTP 传输及浏览器 dashboard

## 适用场景

- 让 AI agent 读取并校验 KiCad 项目的 ERC/DRC
- 在 AI 协助下生成 BOM 与 Gerber 制造文件
- 本地浏览器 dashboard 查看 PCB 项目状态

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 230 --> 335
    line [238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 319, 324, 327]
```

2026-11-26 238 → 2026-12-25 327（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b253033faafc` · [字段定义](../../DATASET.md)*
