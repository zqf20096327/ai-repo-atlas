# mearlhq/mearl

⭐ 119 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 操作与验证网页/桌面/手机的 CLI/Skill/MCP 工具**

复用用户已登录的 Chrome/Edge，提供 CLI、Skill、MCP 与 TypeScript SDK，使 AI Agent 能执行网页点击填表、抓包与实时接口 Mock、带 Cookie 发请求、视口与 WebView 模拟，并可经官方 Provider 扩展到桌面原生 App 与 Android/iOS 真机。默认本机 IPC 与 Native Messaging 本地通信，支持人工接管。需 Node.js ≥ 20.18.0，桌面与手机目标需按需安装对应 Provider；Apache-2.0 许可。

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

- CLI/Skill/MCP/TS SDK 多种接入方式覆盖网页操作、抓包与实时 Mock
- 复用已登录浏览器登录态，免另下浏览器，支持免标签页带 Cookie 发请求
- 官方 Provider 扩展到 macOS/Windows/Linux 原生 App 与 Android/iOS 真机
- 默认本机 IPC + Native Messaging 通信，数据不经第三方中转

## 适用场景

- 让 AI Agent 在已登录的真实浏览器里操作页面并截图验证
- 复现问题时抓取本次新增请求并临时 Mock 接口验证空态
- 在连接的 Android/iOS 真机上让 Agent 打开页面并截图

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: 直接复用你日常已登录的 Chrome / Edge，无需另下浏览器；一套 CLI / Skill / MCP 即可覆盖网页操作、网络抓包与实时 Mock，并按需扩展到桌面原生 App 与手机真机。
> L23: 支持 **Claude Code、Codex、Antigravity、WorkBuddy** 等任意 Agent；默认全本地通信（本机 IPC + Native Messaging），数据不经第三方中转，随时可暂停由人工接管。
> L34: - **低上下文复用流程**：默认使用 CLI、Skill 与 `mearl run` 批量脚本（亦提供 TS SDK 与可选 MCP），可将重复流程沉淀为带工具箱界面的 Skill。

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 6 --> 129
    line [16, 27, 37, 50, 60, 70, 90, 119]
```

2026-12-12 16 → 2026-12-19 119（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b79a624910ef` · [字段定义](../../DATASET.md)*
