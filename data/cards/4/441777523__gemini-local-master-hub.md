# 441777523/gemini-local-master-hub

⭐ 137 · JavaScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://www.npmjs.com/package/gemini-local-master-hub) · 个人维护 · 中文 README

**把 Gemini 网页/桌面端接入本机 48 个工具与多智能体派活的 MCP hub**

一个跨平台（Windows/macOS/Linux）MCP 服务器，向 Gemini 网页版、桌面端及任意 stdio MCP 客户端提供 48 个本地工具：代码读写与 Git 操作、免 Shell 的 Node/Python 脚本执行、双栈浏览器接管（桥接 cua-driver 与 chrome-devtools-mcp）、Windows 桌面 GUI 操控、WinRT OCR/模板找图/视觉识图，以及 dispatch_agent 把任务异步派给用户自选的本机智能体。支持 Tailscale Funnel、Cloudflare Tunnel 与 --stdio 三种接入方式，鉴权提供 SecretPath 与 OAuth 2.1+PIN 两种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个本地工具统一接入 Gemini Custom apps 或任意 MCP 客户端
- dispatch_agent 可插拔派活给本机 Claude Code/Codex/Cline 等智能体，支持多任务并发等待
- Tailscale Funnel 免域名固定 HTTPS + SecretPath 一键换锁 / OAuth 2.1+PIN 二选一鉴权
- 零重型依赖：无需 Python/OpenCV/ripgrep 即可运行核心能力（L56）

## 适用场景

- 让 Gemini 网页版直接读写本地代码库并跑脚本、跑检查
- 把大型工程任务异步派给本机已装的 AI 编程智能体并验收结果
- 通过对话操控浏览器与 Windows 桌面软件（含 OCR 定位与找图）
- 手机/外网经 Tailscale 或 Cloudflare Tunnel 安全访问本机 MCP

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Gemini Local Master Hub（v1.7.0）** 现已全面支持 **Windows / macOS / Linux 三端原生运行**，内置 **Tailscale Funnel（无需买域名免费固定 `*.ts
> L17: - **多端协同 = 中控大脑**：遇到超大型多文件工程或长耗时任务，用 `dispatch_agent` 一键异步派活给**你自己选定接入**的本机智能体（Claude Code / Codex / Cline / OpenCo

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 150
    line [3, 6, 20, 61, 72, 95, 109, 115, 125, 130, 134, 137]
```

2026-12-04 3 → 2026-12-17 137（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c7d2fd29540c` · [字段定义](../../DATASET.md)*
