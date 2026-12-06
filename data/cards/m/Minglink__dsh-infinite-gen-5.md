# Minglink/dsh-infinite-gen-5

⭐ 4,842 · JavaScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**面向多 AI Agent 宿主的全自动开源逆向工程插件工作台**

一套以 MCP 服务端形式接入 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的逆向工程插件与可视化工作台，整合 Ghidra 静态分析、内置 xdec、无头 x64dbg 调试、Unicorn 仿真脱壳、容器解包、流量采集与解密等 44 个工具与 8 个工作流技能。Windows x64 提供约 413 MB 自包含安装包，解压后运行 install.bat 安装；多宿主共享同一套运行时目录。许可为 CC BY-NC-SA 4.0，限非商业使用，仅限自有或合法授权目标。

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

- 44 个分析工具（Core 8 / Full 44 两种模式）+ 8 个工作流技能 + 10 标签工作台
- 四种分析引擎：Ghidra 静态、内置 xdec（ARM64/Mach-O）、无头 x64dbg、Unicorn 仿真脱壳
- 一核四端多宿主原生适配，共享约 413 MB 运行时目录
- 内置 HTTP/HTTPS 采集、TLS 解密、PyInstaller/ASAR/BSJB 解包

## 适用场景

- 对新样本做快速分诊与关键函数定位
- 在授权目标上做断点、内存、寄存器的动态验证
- 提取通信协议与配置，做抓包分帧与 XOR/AES 候选分析
- 版本差异与补丁对比分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L69: |**通用 MCP 客户端**（Cursor / Windsurf / Cline 等）|标准 Stdio MCP Server（`node mcp_server.js`）|纯 stderr 日志重定向保护 JSON-RPC st


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `3e12e84add0a` · [字段定义](../../DATASET.md)*
