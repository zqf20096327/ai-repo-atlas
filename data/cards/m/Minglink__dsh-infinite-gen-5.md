# Minglink/dsh-infinite-gen-5

⭐ 5,491 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**面向 AI 编程 Agent 的开源逆向工程 MCP 服务器与工作台**

一套通过 Stdio MCP 服务端向 DeepSeek Harness、Claude Code、Antigravity、Codex CLI 等宿主提供二进制分析能力的插件与可视化工作台，整合 Ghidra 静态反编译、内置 xdec、无头 x64dbg 动调、Unicorn 仿真脱壳、容器解包与流量解密，提供 44 个工具、9 个工作流技能和 10 标签 IDE 界面。Windows x64 提供自包含安装包，内置 JDK/Python 等运行时；许可为 CC BY-NC-SA 4.0，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议接入多种 AI Agent 宿主，一核多端共享约 413 MB 运行时
- 44 个分析工具与 9 个逆向工作流技能（triage/diff/debug-live 等）
- 整合 Ghidra、x64dbg、Unicorn、xdec 四类引擎的静态与动态分析
- 10 标签可视化工作台，含伪代码/汇编双栏与 SVG CFG

## 适用场景

- 给 Claude Code 或 Codex 接入逆向分析工具
- 对授权样本做快速分诊与函数级深挖
- 提取通信协议并尝试解密流量
- 对比软件版本差异做补丁分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L55: |许可|CC BY-NC-SA 4.0（免费开源，非商业使用）|

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 24 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4779 --> 5543
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988, 5012, 5081, 5123, 5155, 5175, 5199, 5225, 5306, 5342, 5366, 5381, 5405, 5467, 5480, 5480]
```

2026-12-06 4,842 → 2027-01-02 5,480（+638）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `b8ed637367d9` · [字段定义](../../DATASET.md)*
