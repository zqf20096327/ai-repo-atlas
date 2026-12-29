# crngo/mcp-cli

⭐ 438 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/crngo/mcp-cli) · [官网](https://crngo.github.io/mcp-cli/) · 个人维护

**Windows 下的 MCP 服务器命令行客户端，带检查器与配置编辑器**

面向 Windows 10/11 的 Model Context Protocol 命令行客户端，提供三类核心功能：mcp inspect 列出服务器声明的工具、资源与提示；mcp call 以工具名加 JSON 载荷发起调用并读取原始响应，支持 verbose 模式查看请求/响应；内置 JSON 配置编辑器用于注册服务器条目、边输入边校验。目标用户为将 MCP 服务器接入客户项目并做交付前验证的后端工程师。README 以参考页形式呈现，未给出安装命令；声明为独立客户端，不隶属任何 MCP 相关厂商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mcp inspect 列出服务器声明的工具、资源与提示
- mcp call 以工具名+JSON 载荷调用，支持 verbose 输出请求/响应
- 内置 JSON 配置编辑器，边输入边校验
- 工具清单可导出为项目文档

## 适用场景

- 交付前检查客户项目中 MCP 服务器的工具契约
- 调试 MCP 服务器时反复调用工具并查看原始响应
- 以版本化配置文件管理多个服务器条目

## 场景标签

 · 领域:开发者工具/MCP 客户端

## 证据(README 行号)

> L1: Mcp Cli - Command Line Client for MCP Servers on Windows 10/11
> L25: Most mornings start with `mcp inspect` against whatever server shipped a new build overnight. The inspector lists t
> L31: I point it at the config file first. The built-in JSON config editor is where I register servers, copy a working en

## 星数曲线

```mermaid
xychart-beta
    title "crngo/mcp-cli 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14 --> 476
    line [52, 188, 263, 371, 438, 438]
```

2026-12-24 52 → 2026-12-29 438（+386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99c516382ab5` · [字段定义](../../DATASET.md)*
