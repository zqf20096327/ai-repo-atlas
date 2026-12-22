# oaslananka/kicad-mcp-pro

⭐ 316 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**把 AI agent 接入 KiCad 电路设计流程的 MCP 服务器**

Model Context Protocol 服务器，向 MCP 客户端暴露 KiCad 原理图/PCB 的工具、资源与提示，覆盖 ERC/DRC 校验、DFM 检查、BOM 分析与制造导出；ERC/DRC 与导出管线调用 KiCad 自身引擎，信号完整性等为闭式一阶估算（约 5–10% 精度）。默认以只读 `default` 配置文件启动 25 个工具，写操作经 `build` 配置控制，`release` 模式提供人工把关的交接流程。经 uv/uvx 或 npm 安装，支持 stdio 与 Streamable HTTP 传输及浏览器 dashboard。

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

- 默认只读 profile（25 个审查工具），build/release 模式提供受控编辑与人工把关
- ERC/DRC 与导出驱动 KiCad 自身引擎，报告 76.6% 程序化覆盖 parity
- 支持 stdio 与 Streamable HTTP 传输，提供本地浏览器 dashboard
- 遥测默认关闭，Cloud 远程为可选并需设备配对与 OAuth 授权

## 适用场景

- 用 Claude Desktop/Cursor 等 MCP 客户端审查 KiCad 项目的 ERC/DRC 与 DFM
- 导出制造文件与 Gerber 并做 BOM 分析
- 通过受控写模式让 AI 修改原理图/PCB 后人工放行

## 场景标签

 · 领域:EDA/电子设计自动化

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 
> L240: KiCad MCP Pro supports `stdio` and Streamable HTTP. Streamable HTTP is served at

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 224 --> 324
    line [232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304, 306, 307, 316, 316]
```

2026-11-23 232 → 2026-12-22 316（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `315a200d192e` · [字段定义](../../DATASET.md)*
