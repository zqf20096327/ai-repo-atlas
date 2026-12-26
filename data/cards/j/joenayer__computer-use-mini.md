# joenayer/computer-use-mini

⭐ 8 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/joenayer/computer-use-mini) · [官网](https://joenayer.github.io/computer-use-mini/) · 个人维护

**通过一个 HTTPS MCP 链接让 AI 客户端操控本地电脑与已登录 Chrome**

以单个 Rust 二进制（mini-mcpd）提供的 MCP 服务器：将 Shell、PTY、文件系统、桌面 GUI 与已登录浏览器等 21 个工具通过 Streamable HTTP 暴露给 Gemini、Claude、ChatGPT、Cursor 等 AI 客户端。内置 Cloudflare Quick Tunnel 生成单一 HTTPS URL，免去 OAuth 流程；配 Chrome MV3 扩展支持已登录标签页与人工接管（2FA/CAPTCHA 暂停）。提供 loopback 控制中心做按 agent 的权限粒度控制与 audit.jsonl 审计。支持 cargo/brew/scoop/nix/AUR 与安装脚本，无 Node/Docker 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 strict-schema 工具（约 <5,000 tokens），覆盖 Shell/PTY/FS/浏览器/桌面 GUI/batch
- 单一 HTTPS URL 接入云端 AI 客户端，内置 1-click Cloudflare Quick Tunnel
- Chrome MV3 扩展支持已登录标签页与人工接管（Take control/Done）
- Control Center 支持按 agent 链接、逐工具权限开关与 audit.jsonl 审计日志

## 适用场景

- 让 ChatGPT/Claude 等网页端 AI 操作本地文件、终端与桌面 GUI
- 让 AI 使用已登录 Chrome 完成需要登录态的网页任务，人工接管处理 2FA
- 为不同 agent 分配只读/受限/完全等差异化工具权限并留存审计记录

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: **One HTTPS link for local computer use and your real signed-in Chrome.**
> L99: `computer-use-mini` (`mini-mcpd`) consolidates the full stack into one zero-`unsafe` Rust binary:
> L103: - **Fast, Small, and Token-Efficient**: 21 strict-schema tools (`< 5,000` tokens, 94% smaller than 92-tool stacks)

## 星数曲线

```mermaid
xychart-beta
    title "joenayer/computer-use-mini 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 9
    line [5, 7, 8, 8]
```

2026-12-18 5 → 2026-12-26 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e1e0b7bcee75` · [字段定义](../../DATASET.md)*
