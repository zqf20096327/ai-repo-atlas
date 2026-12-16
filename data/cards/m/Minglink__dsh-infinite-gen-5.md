# Minglink/dsh-infinite-gen-5

⭐ 4,988 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**给 AI 编程宿主接入全自动二进制逆向能力的 MCP 工作台**

IG5 是面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及任意 Stdio MCP 客户端的开源逆向工程插件与可视化工作台，提供 44 个分析工具、8+1 个工作流技能与 10 标签工作台界面，整合 Ghidra 静态反编译、内置 xdec（ARM64/Mach-O）、x64dbg 无头调试、Unicorn 仿真脱壳，以及 PyInstaller/ASAR 容器解包、.NET BSJB 解码与 HTTP/HTTPS 流量采集。通过 install.bat 或 install_multihost.ps1 一键挂载多宿主并共享同一套约 413 MB 运行时，仅支持 Windows x64，许可为 CC BY-NC-SA 4.0（非商业）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一核四端：单套核心引擎同时适配 DSH/Antigravity/Claude Code/Codex 四类宿主
- 四引擎整合：Ghidra 静态 + xdec + x64dbg 无头动调 + Unicorn 仿真脱壳
- 44 个 MCP 工具与 8 个工作流技能（triage/diff/debug-live/crypto/protocol 等）
- 跨格式覆盖：PE/ELF/Mach-O/APK/ASAR/PyInstaller/.NET BSJB 与 TLS 流量解密

## 适用场景

- 给 Claude Code 或 Codex 接入逆向工程 MCP 工具链
- 对自有或授权样本做快速分诊与单函数深挖
- 分析补丁差异与还原通信协议、提取解密候选
- 通过可视化工作台边逆向边查看伪代码与 CFG

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **无限五代（Infinite Gen 5 / IG5，仓库 `dsh-infinite-gen-5`）** 是一套面向 **DeepSeek Harness（DSH）、Claude Code、Google Antigravity
> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L126: |🔍 静态分析|函数、字符串、交叉引用、反编译、CFG、类型、结构体、虚表与跳转表检视|支持情况依赖具体后端；部分分析与未决结果保留标记|

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4828 --> 5003
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988]
```

2026-12-06 4,842 → 2026-12-16 4,988（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `986bddff5420` · [字段定义](../../DATASET.md)*
