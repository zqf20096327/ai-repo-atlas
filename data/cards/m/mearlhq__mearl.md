# mearlhq/mearl

⭐ 166 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 操作并验证网页、桌面与手机的工具**

Mearl 提供一套 CLI、Skill 与 MCP 接入方式，复用用户已登录的 Chrome/Edge 浏览器，让 AI Agent 执行网页操作、网络抓包、接口 Mock、带 Cookie 发请求，并可通过可选 Provider 扩展到桌面原生应用与 Android/iOS 真机。默认本机 IPC 与 Native Messaging 通信，支持人工接管。要求 Node.js ≥ 20.18.0，通过 npm 安装，源码构建另需 Node.js ≥ 22.23.4 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于元素编号快照（@e1/@e2）的网页操作、截图与文件上传下载
- 检查点抓包与实时接口 Mock，可复用登录态免标签页发 HTTP 请求
- 通过 Desktop/Mobile Provider 操作 macOS/Windows/Linux 原生应用与手机真机
- 提供 TS SDK、mearl run 脚本与可安装的 Skills/工具箱生态

## 适用场景

- 让 AI Agent 在已登录的浏览器里执行页面操作并截图验证
- Mock 接口响应来验证页面空态和异常分支
- 通过 Agent 在手机真机或桌面应用上执行操作与调试

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: 直接复用你日常已登录的 Chrome / Edge，无需另下浏览器；一套 CLI / Skill / MCP 即可覆盖网页操作、网络抓包与实时 Mock，并按需扩展到桌面原生 App 与手机真机。
> L24: 支持 **Claude Code、Codex、Antigravity、WorkBuddy** 等任意 Agent；默认全本地通信（本机 IPC + Native Messaging），数据不经第三方中转，随时可暂停由人工接管。
> L39: ### 1. 接入你的 Agent

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 17 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1 --> 181
    line [16, 27, 37, 50, 60, 70, 90, 119, 135, 145, 155, 156, 158, 157, 158, 163, 166]
```

2026-12-12 16 → 2026-12-31 166（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2ad931d6ddb0` · [字段定义](../../DATASET.md)*
