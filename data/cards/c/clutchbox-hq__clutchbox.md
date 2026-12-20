# clutchbox-hq/clutchbox

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/clutchbox-hq/clutchbox) · [官网](https://www.clutchbox.dev) · 组织维护

**为 AI Agent 同步登录态的 Chrome 扩展与自托管服务**

由 Chrome 扩展按站点捕获 cookies 并单向同步到服务端，Agent 侧通过 CDP、Playwright、browser-use、Stagehand 等运行时适配器应用最新登录态，无需输入密码或处理 2FA。面向两类使用者：个人让 Claude/ChatGPT 等助手以本人身份在托管的浏览器计算机上运行；开发者通过 TypeScript SDK 为应用用户开分会话。整个产品可自托管（Docker + E2B API key），cookies 以 AES-256-GCM 加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chrome 扩展按站点捕获 cookies，单向同步到 Agent 浏览器，密码/passkey/2FA 密钥不离开本机
- 提供 @clutchbox/apply、playwright、runtime-e2b 等多运行时适配器
- TypeScript SDK 按 REST API 开分会话并经 CDP 驱动浏览器
- 支持 Docker + E2B 自托管，含 MCP 服务器供 Agent 接入

## 适用场景

- 让 Claude Code、Codex 等 Agent 以我的登录身份操作指定网站
- 为应用的用户各自开一个已登录的浏览器会话供自动化使用
- 在自己控制的 E2B 沙箱中运行保持登录的 Agent 浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: A Chrome extension keeps the sign-ins for the sites you pick in sync, one way, to where your agents run: a hosted c
> L75: The web app is the whole product for one organization: sign-in, browser sync, a computer per member on your own E2B
> L102: |`plugins/clutchbox`|The agent plugin for Claude Code, Codex, Claude, and ChatGPT: the hosted service's MCP server

## 星数曲线

```mermaid
xychart-beta
    title "clutchbox-hq/clutchbox 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7141bb9d63c2` · [字段定义](../../DATASET.md)*
