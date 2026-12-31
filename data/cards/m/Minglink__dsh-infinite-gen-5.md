# Minglink/dsh-infinite-gen-5

⭐ 5,467 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**给 AI 编程宿主接入全自动二进制逆向能力的 MCP 工作台**

一套面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的开源逆向工程插件与可视化工作台，提供 44 个分析工具、8-9 个工作流技能与 10 标签 IDE 界面。整合 Ghidra 静态分析、内置 xdec（ARM64/Mach-O）、x64dbg 无头调试与 Unicorn 仿真脱壳，另含容器解包、流量采集与协议还原。Windows x64 提供约 413 MB 自包含安装包，多宿主共享同一运行时；许可为 CC BY-NC-SA 4.0，仅限非商业使用。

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

- 一核四端：单一引擎同时适配 DSH / Claude Code / Antigravity / Codex 与任意 Stdio MCP 客户端
- 四引擎整合：Ghidra 静态 + 内置 xdec + x64dbg 无头动调 + Unicorn W→X 自动脱壳
- 支持 Core 8 / Full 44 工具集切换与全自动审批模式
- 内置 Electron ASAR、PyInstaller、.NET BSJB 等容器解包与 HTTPS 流量采集

## 适用场景

- 为 Claude Code 或 Codex 接入逆向分析工具，直接丢样本路径让 AI 分析
- 新恶意样本快速分诊与关键函数定位
- 授权目标的动态调试与协议配置提取
- 版本差异比对与补丁分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 22 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 4780 --> 5529
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988, 5012, 5081, 5123, 5155, 5175, 5199, 5225, 5306, 5342, 5366, 5381, 5405, 5467]
```

2026-12-06 4,842 → 2026-12-31 5,467（+625）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 low · 依据 README sha `8f87840f3ed7` · [字段定义](../../DATASET.md)*
