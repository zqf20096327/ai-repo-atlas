# bethington/ghidra-mcp

⭐ 6,480 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**面向逆向工程工作流的 Ghidra MCP 服务器，供 AI 客户端调用**

将 Ghidra 的逆向工程能力通过 Model Context Protocol 暴露给 AI 客户端与自动化框架的桥接服务器，包含 Ghidra 扩展（HTTP 服务）与 Python MCP bridge 两个组件。提供 219 个工具，覆盖反编译、调用图、P-code 仿真、调试器端点、批量重命名/注释、跨二进制文档迁移等读写操作；在工具层强制命名与类型约定，支持 GUI 与 headless 模式及 Docker 部署。安装需 Ghidra 12.2、Java 25 与 uv，bridge 通过 release wheel 安装，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 219 个 MCP 工具，含写操作（重命名/类型/注释/脚本执行）
- P-code 仿真与 16 个调试器端点（dbgeng/gdb/lldb）
- 工具层约定强制：auto-fix/warn/reject 三级行为
- headless 模式支持 Docker 与 CI/CD 部署

## 适用场景

- 在 AI 客户端中让模型分析、注释和重命名二进制函数
- 批量文档化大型二进制并在版本间迁移注释
- 无 GUI 的流水线中自动化运行 Ghidra 分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L25: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L34: > the MCP server your AI client talks to. The bridge is current and supported.
> L92: - **Headless and GUI modes** — Run with or without the Ghidra GUI. Docker-ready for CI/CD pipelines and automated a

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6197 --> 6505
    line [6222, 6231, 6238, 6255, 6262, 6274, 6287, 6304, 6316, 6325, 6331, 6359, 6373, 6383, 6388, 6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480]
```

2026-11-13 6,222 → 2026-12-12 6,480（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `16ffcf1f1800` · [字段定义](../../DATASET.md)*
