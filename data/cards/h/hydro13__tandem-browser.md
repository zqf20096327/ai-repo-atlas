# hydro13/tandem-browser

⭐ 639 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hydro13/tandem-browser) · [官网](https://tandembrowser.org/) · 个人维护

**供人与 AI 代理共用真实浏览器会话的本地优先浏览器**

基于 Electron 的本地优先浏览器，将 AI 代理置于浏览器运行时内：代理读取无障碍树与 DOM、监听网络请求、可向页面注入 userscript，并在验证码或敏感操作处交还人工控制。通过 MCP 或 350+ 端点的 HTTP API 接入任意模型代理（同机或经 Tailscale 远程），共提供 257 个工具，含 8 层提示注入防护安全边界。提供 macOS 签名安装包、Windows 安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 257 个代理工具，与 HTTP API 全对齐，覆盖标签页、表单、DevTools、会话等 16 类
- 代理在用户真实登录会话中操作，站点无需接入新协议
- 8 层安全边界隔离网页内容与代理层，含提示注入防护
- 模型无关：MCP 或 HTTP 接入，同机与 Tailscale 远程可并行

## 适用场景

- 让代理在已登录的真实会话中完成无 API 的 SaaS 操作
- 由代理向任意网站注入自定义 userscript 改写页面
- 人与多个代理在同一浏览器中协作并显式交接任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Tandem is a local-first Electron browser that shifts the AI from a sidebar next
> L37: - **Bring any AI** — Tandem is model-agnostic. Any agent that speaks MCP
> L50: Connect via **MCP** (Claude Code, Claude Desktop, Cursor, Windsurf, Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "hydro13/tandem-browser 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12"]
    y-axis "stars" 630 --> 640
    line [631, 633, 632, 633, 634, 636, 635, 636, 637, 639, 639]
```

2026-11-13 631 → 2026-12-12 639（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d9bdd1e6f50b` · [字段定义](../../DATASET.md)*
