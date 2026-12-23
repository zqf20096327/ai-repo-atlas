# gi-dellav/zerostack

⭐ 1,807 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/gi-dellav/zerostack) · [官网](https://gi-dellav.github.io/zerostack/) · 个人维护

**面向开发者的 Rust 轻量编码 agent，终端内多模型代码助手**

以 Rust 编写的终端编码 agent，提供多供应商接入（OpenRouter/OpenAI/Anthropic/Gemini/Ollama）、标准编码工具集、五档权限模式、会话保存与自动压缩、基于 crossterm 的终端 UI，以及 code/plan/review/debug 等 16 种内置提示模式。支持 MCP 服务器、子代理并行探索代码库、Markdown 持久记忆与 prompt chaining。可通过脚本、cargo、Homebrew、Nix 安装，可选 bubblewrap/zerobox 沙箱运行 bash 命令；Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档权限模式（restrictive 至 yolo）配 per-tool glob 规则与会话允许清单
- 16 种内置系统提示模式，运行时通过 /prompt 切换
- 多供应商支持含 OpenRouter、Ollama 本地运行时及自定义 provider
- 可选 bubblewrap/zerobox 沙箱，含凭证目录遮蔽与网络命名空间隔离

## 适用场景

- 在终端中让 AI 直接读写文件、运行命令完成编码任务
- 用 plan/review/debug 等模式分别处理规划、代码评审与调试
- 在低配硬件上运行占用内存较小的编码 agent
- 通过 MCP 服务器或子代理扩展工具能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: Minimal coding agent written in Rust, inspired by pi and opencode.
> L12: - **Multi-provider**: OpenRouter, OpenAI, Anthropic, Gemini, Ollama, plus custom providers
> L22: - **ACP support** (gated): Agent Communication Protocol server — lets editors (Zed, etc.) connect to zerostack as a

## 星数曲线

```mermaid
xychart-beta
    title "gi-dellav/zerostack 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1756 --> 1811
    line [1761, 1760, 1761, 1762, 1763, 1761, 1764, 1765, 1766, 1765, 1768, 1780, 1784, 1785, 1786, 1789, 1790, 1791, 1793, 1796, 1798, 1801, 1807, 1807]
```

2026-11-24 1,761 → 2026-12-23 1,807（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d9e4c48caa4f` · [字段定义](../../DATASET.md)*
