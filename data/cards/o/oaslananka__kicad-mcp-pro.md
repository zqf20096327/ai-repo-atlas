# oaslananka/kicad-mcp-pro

⭐ 306 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/oaslananka/kicad-mcp-pro) · [官网](https://oaslananka.github.io/kicad-mcp-pro/) · 个人维护

**面向 KiCad 用户的 MCP 服务器：让 AI 代理驱动原理图/PCB 审查流程**

KiCad 的 Model Context Protocol 服务器，暴露工具、资源与提示，覆盖原理图、PCB、ERC/DRC 校验、DFM 检查、BOM 分析与制造导出。默认以受限 default 配置启动（25 个只读工具），build 模式提供受控写入，release 模式带人工门禁的交付流程；ERC/DRC 调用 KiCad 自身引擎，信号/电源完整性等工具为一阶估算。支持 stdio 与 Streamable HTTP 传输、本地浏览器 dashboard、可选 Cloud 远程接入，遥测默认关闭。安装走 PyPI（uvx）或 npm wrapper，另有 KiCad 插件开发预览。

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

- MCP 工具覆盖原理图、PCB、ERC/DRC、DFM、BOM 与制造导出
- default/build/release/expert 分级配置文件控制工具暴露面
- stdio 与 Streamable HTTP 双传输，附本地浏览器 dashboard
- 可选 Cloud Connector 配对，编辑需 OAuth 与项目级授权

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端审查 KiCad 项目的 ERC/DRC
- 导出制造文件与 BOM 前做 DFM 检查
- 通过浏览器 dashboard 本地查看与管理 KiCad 项目

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L36: KiCad MCP Pro is a Model Context Protocol server for KiCad EDA workflows. It exposes tools, resources, and prompts 
> L38: The server now starts with the bounded `default` profile: 25 read-only review tools instead of the complete expert 

## 星数曲线

```mermaid
xychart-beta
    title "oaslananka/kicad-mcp-pro 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 215 --> 312
    line [223, 225, 227, 229, 230, 232, 233, 238, 242, 245, 244, 250, 252, 255, 257, 262, 268, 274, 287, 292, 295, 296, 297, 299, 303, 304]
```

2026-11-18 223 → 2026-12-17 304（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1172b188abca` · [字段定义](../../DATASET.md)*
