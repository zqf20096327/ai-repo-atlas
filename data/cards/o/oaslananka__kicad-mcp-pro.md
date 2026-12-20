# oaslananka/kicad-mcp-pro

⭐ 307 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**连接 AI agent 与 KiCad 原理图/PCB 工作流的 MCP 服务器**

面向 KiCad EDA 工作流的 Model Context Protocol 服务器，暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出，强调受控编辑与人工把关的发布流程。默认以只读 profile 启动（25 个评审工具），可选 build/release/expert 档位；ERC/DRC 与导出实际驱动 KiCad 自身引擎，信号完整性等工具为一阶估算（约 5–10% 精度），遥测默认关闭。经 PyPI/npm 发布，支持 stdio 与 Streamable HTTP 传输及浏览器 dashboard。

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

- 暴露 MCP 工具覆盖原理图、PCB、ERC/DRC、DFM、BOM 与制造导出
- 渐进式 profile：默认 25 个只读工具，编辑与发布需更高档位
- 支持 stdio 与 Streamable HTTP 传输及本地浏览器 dashboard
- 可选 Cloud 远程连接需设备配对与项目级权限授权

## 适用场景

- 在 Cursor/Claude Desktop 等 MCP 客户端中审阅 KiCad 设计并执行 DRC/ERC
- 对 PCB 设计做 DFM 检查与制造文件准备
- 通过本地 HTTP 端点或 dashboard 让多个 AI 客户端访问同一 KiCad 项目

## 场景标签

 · 领域:电子设计自动化/开发工具

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 222 --> 314
    line [229, 230, 232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307]
```

2026-11-21 229 → 2026-12-20 307（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `eca5a8256d01` · [字段定义](../../DATASET.md)*
