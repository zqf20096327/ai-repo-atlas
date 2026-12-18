# zackruce/fxckmcp

⭐ 68 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zackruce/fxckmcp) · 个人维护

**本地 PC MCP 服务器：让浏览器与桌面 AI 安全操作本机**

零 npm 依赖的 Node.js MCP 服务器，配可选零 crate 的 Rust 加速核心（约 537 KB）与本地回环暗色仪表盘。提供 36 个工具：文件读写与编辑、PNG/JPEG 等原生图片块、PDF/DOCX/XLSX 文档读写、代码搜索、交互式 REPL、进程管理与 git 操作。通过 Tailscale Funnel / Cloudflare Tunnel 暴露 HTTPS URL 供 ChatGPT、Claude Web、Gemini Web 接入，或以 --stdio/Docker 方式供本地客户端使用；含文件夹隔离与需仪表盘批准的破坏性命令拦截机制。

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

- 36 个本地 PC 工具，支持原生图片与 PDF/DOCX/XLSX 文档读写
- 破坏性命令需在回环仪表盘点击批准生成单次 approval_token
- Tailscale Funnel / Cloudflare Tunnel 提供浏览器 AI 的 HTTPS 接入
- --stdio 模式零开放端口供 Claude Desktop/Cursor/Windsurf 本地使用

## 适用场景

- 在 ChatGPT/Claude 网页端直接读写本机项目文件
- 让桌面 AI 客户端本地执行搜索、编辑与测试
- 允许 AI 查看 PDF/DOCX/XLSX 与截图内容

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L26: **Give ChatGPT, Claude Web, Gemini Web / Stitch, and local desktop AI clients (Claude Desktop, Cursor, Windsurf) sa
> L30: **FxckMcp v2.0.0** pairs a **zero-dependency Node.js MCP server** with an optional **zero-crate Rust acceleration c
> L57: 2. **Connect remotely or locally:** Use a free **Tailscale Funnel** / **Cloudflare Quick** HTTPS URL for browser AI

## 星数曲线

```mermaid
xychart-beta
    title "zackruce/fxckmcp 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 38 --> 64
    line [40, 62]
```

2026-12-17 40 → 2026-12-18 62（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8cb55a779d02` · [字段定义](../../DATASET.md)*
