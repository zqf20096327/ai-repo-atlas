# zackruce/fxckmcp

⭐ 93 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zackruce/fxckmcp) · 个人维护

**让网页版/桌面 AI 客户端通过 MCP 安全访问本机文件的本地 MCP 服务器**

零 npm 依赖的 Node.js MCP 服务器，附可选的零 crate Rust 加速核心（约 537 KB，可用环境变量回退到纯 Node）。内置 36 个工具：文件读写与编辑、代码库分页搜索、交互式 REPL 控制、进程管理、原生 image 块返回 PNG/JPEG 等，以及无外部依赖的 PDF/DOCX/XLSX 读写。安全机制包括文件夹隔离（Folder Jail）、破坏性命令审批令牌、只读模式。浏览器端 AI 经 Tailscale Funnel 或 Cloudflare 隧道连接，本地桌面客户端走 --stdio 或 Docker。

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

- 36 个内置本机工具：文件编辑、搜索、REPL、进程管理、git diff、测试运行
- 原生返回 PNG/JPEG/GIF/WebP 图像块，零外部依赖读写 PDF/DOCX/XLSX
- 破坏性命令需本地 dashboard 点击审批生成一次性 SHA-256 绑定令牌
- 支持 Tailscale Funnel / Cloudflare 隧道给浏览器 AI，--stdio/Docker 给本地客户端

## 适用场景

- 让 ChatGPT/Claude/Gemini 网页版读写本地项目文件并运行测试
- 给 Claude Desktop/Cursor 等本地客户端配置零开放端口的 stdio MCP 服务器
- 通过 Tailscale Funnel 获得永久 HTTPS URL 供远程 AI 长期连接
- 在受限权限下（只读/审批令牌）让 AI 安全操作个人电脑

## 场景标签

 · 领域:AI 基础设施/MCP 工具

## 证据(README 行号)

> L26: **Give ChatGPT, Claude Web, Gemini Web / Stitch, and local desktop AI clients (Claude Desktop, Cursor, Windsurf) sa
> L30: **FxckMcp v2.0.0** pairs a **zero-dependency Node.js MCP server** with an optional **zero-crate Rust acceleration c
> L57: 2. **Connect remotely or locally:** Use a free **Tailscale Funnel** / **Cloudflare Quick** HTTPS URL for browser AI

## 星数曲线

```mermaid
xychart-beta
    title "zackruce/fxckmcp 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 35 --> 98
    line [40, 62, 68, 74, 78, 85, 89, 90, 91, 92, 93, 93]
```

2026-12-17 40 → 2027-01-01 93（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9b0c528eb466` · [字段定义](../../DATASET.md)*
