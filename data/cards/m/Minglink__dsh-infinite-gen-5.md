# Minglink/dsh-infinite-gen-5

⭐ 5,012 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Minglink/dsh-infinite-gen-5) · [官网](https://deepseek.stream/plugins/dsh-infinite-gen-5) · 个人维护 · 中文 README

**给 AI 编程 Agent 提供全自动二进制逆向分析能力的 MCP 工作台**

面向 DeepSeek Harness、Claude Code、Google Antigravity、OpenAI Codex CLI 及通用 MCP 客户端的全自动逆向工程插件与可视化工作台，提供 44 个分析工具、8+1 个工作流技能和 10 标签 IDE 界面，整合 Ghidra 静态分析、内置 xdec 反编译、x64dbg 无头调试、Unicorn 仿真脱壳、PyInstaller/ASAR/.NET 容器解包与 HTTPS 流量解密。以 Windows x64 自包含安装包（约 413 MB）分发，多宿主共享同一运行时；许可为 CC BY-NC-SA 4.0（非商业）。项目声明独立维护，与 DeepSeek 官方无隶属关系。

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

- 单一 MCP 服务端（mcp_server.js）同时适配四类 Agent 宿主与任意标准 MCP 客户端
- 整合 Ghidra 静态分析、xdec、无头 x64dbg 动调与 Unicorn W→X 自动脱壳四类引擎
- 支持 PyInstaller/ASAR/.NET BSJB 容器解包与 HTTP/HTTPS 流量采集解密
- 自带 10 标签可视化工作台（伪代码/ASM/CFG/熵光谱等）

## 适用场景

- 让 Claude Code/Codex 等 Agent 直接对二进制样本做分诊与反编译
- 对授权目标做断点调试与寄存器/内存级动态验证
- 提取通信协议、解密流量并还原配置
- 对补丁版本做差异分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L61: IG5 采用 **「单一核心引擎 + 多宿主原生适配」** 架构，通过零外部依赖的 Stdio MCP 服务端（`mcp_server.js`）与宿主桥接层（`source/mcp_host_bridge.js`），原生支持四大主
> L69: |**通用 MCP 客户端**（Cursor / Windsurf / Cline 等）|标准 Stdio MCP Server（`node mcp_server.js`）|纯 stderr 日志重定向保护 JSON-RPC st

## 星数曲线

```mermaid
xychart-beta
    title "Minglink/dsh-infinite-gen-5 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4825 --> 5029
    line [4842, 4866, 4890, 4940, 4958, 4972, 4980, 4989, 4988, 5012]
```

2026-12-06 4,842 → 2026-12-17 5,012（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `700f7097c1fb` · [字段定义](../../DATASET.md)*
