# Minglink/dsh-infinite-gen-5

⭐ 5,199 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**给 AI 编程 Agent 宿主接入的全自动二进制逆向工程工作台**

面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的开源逆向工程插件与可视化工作台，提供 44 个分析工具、8 个工作流技能与 10 标签工作台界面。整合 Ghidra 静态分析、内置 xdec（ARM64/Mach-O）、无头 x64dbg 动态调试、Unicorn 仿真脱壳、容器解包与 HTTP/HTTPS 流量采集于同一工作流。通过 Stdio MCP 服务端桥接宿主，Windows x64 提供约 413 MB 自包含安装包，Linux/macOS 提供 Lite Core 脚本。许可为 CC BY-NC-SA 4.0（非商业）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个分析工具与 8 个工作流技能（triage/deep-dive/debug-live/protocol 等）
- 四引擎整合：Ghidra 静态 + 内置 xdec + 无头 x64dbg + Unicorn 仿真脱壳
- 一核四端：DeepSeek Harness / Antigravity / Claude Code / Codex 原生适配 + 通用 Stdio MCP
- 10 标签 Pro RE IDE 可视化工作台（双栏伪代码/ASM、SVG CFG、Sidecar + MCP App）

## 适用场景

- 给 Claude Code / Codex 等 AI 宿主接入逆向分析 MCP 工具
- 对新样本做自动分诊与关键函数定位
- 授权目标的动态调试与协议/配置提取
- 版本差异与补丁分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L54: |宿主兼容|**DeepSeek Harness `^0.3.0-rc.2`**（2026-12-15 适配 `v0.3.0-rc.2`） · **Antigravity（反重力 Sidecar + MCP App）** · **
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 15 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4807 --> 5234
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988, 5012, 5081, 5123, 5155, 5175, 5199]
```

2026-12-06 4,842 → 2026-12-22 5,199（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9ab2af132e63` · [字段定义](../../DATASET.md)*
