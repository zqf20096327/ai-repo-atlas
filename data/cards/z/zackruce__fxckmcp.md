# zackruce/fxckmcp

⭐ 90 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zackruce/fxckmcp) · 个人维护

**让浏览器端 AI 经 MCP 安全访问本机文件与终端的本地服务器**

FxckMcp 是一个零 npm 依赖的 Node.js MCP 服务器，提供 36 个本机工具：读写文件、读取 PDF/DOCX/XLSX 与图像、搜索代码、交互式 REPL、进程管理、git 查看与测试执行。面向在浏览器中使用 ChatGPT/Claude/Gemini 的用户，通过 Tailscale Funnel 或 Cloudflare 隧道生成 HTTPS URL 接入网页 AI，或以 --stdio 模式接入 Claude Desktop/Cursor 等本地客户端。安全机制包括目录隔离（Folder Jail）、破坏性命令审批令牌、可选只读模式，以及回环地址上的本地控制面板。可选 Rust 核心加速日志读取与搜索，支持纯 Node.js 回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个内置工具覆盖文件读写、文档解析、REPL 交互与进程管理
- 支持 Tailscale Funnel / Cloudflare 隧道接入网页 AI，或 --stdio 本地接入桌面客户端
- 破坏性命令需在本地面板点击审批生成一次性令牌后才可执行
- 原生返回 MCP image 块，读取 PNG/JPEG/GIF/WebP 与 PDF/DOCX/XLSX

## 适用场景

- 让 ChatGPT/Claude 网页版读取并总结本机项目文件夹
- 在浏览器 AI 中编辑代码、运行测试、查看 git diff
- 通过 --stdio 为 Claude Desktop/Cursor 提供零开放端口的本地工具
- 管理远程 PC 上的进程与命令执行（带审批控制）

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L26: **Give ChatGPT, Claude Web, Gemini Web / Stitch, and local desktop AI clients (Claude Desktop, Cursor, Windsurf) sa
> L40: |**Catastrophic Command Guard + Approval Tokens (`lib/safety.js`)**|Even when Shell is ON, destructive commands (`r
> L57: 2. **Connect remotely or locally:** Use a free **Tailscale Funnel** / **Cloudflare Quick** HTTPS URL for browser AI

## 星数曲线

```mermaid
xychart-beta
    title "zackruce/fxckmcp 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 35 --> 95
    line [40, 62, 68, 74, 78, 85, 89, 90]
```

2026-12-17 40 → 2026-12-25 90（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5f505d0ebf79` · [字段定义](../../DATASET.md)*
