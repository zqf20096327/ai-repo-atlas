# Minglink/dsh-infinite-gen-5

⭐ 5,175 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**为四大 AI Agent 宿主接入全自动二进制逆向工程的 MCP 工作台**

面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的开源逆向工程插件与可视化工作台：以 Stdio MCP Server 桥接 Ghidra 静态分析、内置 xdec（ARM64/Mach-O）、无头 x64dbg 动态调试与 Unicorn 仿真脱壳，提供 44 个工具、9 个工作流技能与 10 标签 IDE 界面。仅支持自有或合法授权目标的逆向与安全审计；许可为 CC BY-NC-SA 4.0（非商业）；提供 Windows x64 自包含安装包，含约 413 MB 共享运行时，无需商业 IDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一核心通过 Stdio MCP 服务端接入四个宿主，共享同一套 ~413 MB 运行时
- 整合 Ghidra 静态分析、xdec 反编译、x64dbg 无头调试、Unicorn W→X 自动脱壳
- 支持 PyInstaller/ASAR 容器解包、.NET BSJB 解码、HTTP/HTTPS 流量采集与 TLS 解密
- 提供 Core 8 / Full 44 工具集切换与审批策略配置

## 适用场景

- 给 Claude Code 等 AI 宿主接入逆向分析工具
- 对新样本做架构识别与关键函数分诊
- 在授权目标上做断点、寄存器与内存的动态验证
- 从抓包数据还原通信协议与配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L69: |**通用 MCP 客户端**（Cursor / Windsurf / Cline 等）|标准 Stdio MCP Server（`node mcp_server.js`）|纯 stderr 日志重定向保护 JSON-RPC st

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4809 --> 5208
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988, 5012, 5081, 5123, 5155, 5175]
```

2026-12-06 4,842 → 2026-12-21 5,175（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8c2588e45866` · [字段定义](../../DATASET.md)*
