# Minglink/dsh-infinite-gen-5

⭐ 4,866 · JavaScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**给 AI Agent 宿主接入全自动二进制逆向工作流的 MCP 服务端与工作台**

面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的开源逆向工程插件与可视化工作台：提供 44 个分析工具、8 个工作流技能与 10 标签 IDE，整合 Ghidra 静态分析、内置 xdec 反编译、x64dbg 无头动态调试、Unicorn 仿真脱壳，以及 PyInstaller/ASAR 容器解包、.NET 元数据解码与 HTTP/HTTPS 流量解密。通过 Stdio MCP 服务端桥接宿主，Windows x64 自包含安装包解压后运行 install 脚本接入，多宿主共享同一份运行时。许可为 CC BY-NC-SA 4.0，限非商业用途，仅用于自有或合法授权目标。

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

- 44 个分析工具通过 Stdio MCP 服务端供任意标准 MCP 客户端调用
- 整合 Ghidra/xdec/x64dbg/Unicorn 四引擎，覆盖静态、动态、仿真脱壳
- 一核四端架构：DSH/Antigravity/Claude Code/Codex 共享 ~413 MB 运行时
- 内置 PyInstaller/ASAR 解包、.NET BSJB 解码与 TLS 流量解密

## 适用场景

- 给 Claude Code 等编程 Agent 接入逆向分析工具
- 对授权目标的新样本做快速分诊与函数深挖
- 抓包还原通信协议并提取配置
- 对比二进制版本差异并分析补丁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L69: |**通用 MCP 客户端**（Cursor / Windsurf / Cline 等）|标准 Stdio MCP Server（`node mcp_server.js`）|纯 stderr 日志重定向保护 JSON-RPC st

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4840 --> 4868
    line [4842, 4866, 4866]
```

2026-12-06 4,842 → 2026-12-08 4,866（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1fbcc45e689d` · [字段定义](../../DATASET.md)*
