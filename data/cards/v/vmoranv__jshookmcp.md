# vmoranv/jshookmcp

⭐ 2,144 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/vmoranv/jshookmcp) · [官网](https://vmoranv.github.io/jshookmcp/) · 个人维护 · 中文 README

**给 AI agent 的搜索优先逆向工程 MCP 服务器**

一个面向 AI agent 的 JavaScript/前端逆向工程工作区，以 MCP 服务器形式运行，覆盖 36 个域、839 个工具：浏览器自动化（CDP、反检测、CAPTCHA 显式输入求解）、网络拦截（MITM CA、HTTP/2、WebSocket、GraphQL）、JS 反混淆、WASM 反汇编、进程/内存取证、Frida/Ghidra/IDA 桥接与 APK 分析。通过 search/workflow/full 三档工具画像控制 token 开销，支持 stdio 与 Streamable HTTP 传输、会话恢复与多 agent 共享 daemon。遥测默认开启，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search/workflow/full 三档工具画像，search 档约 3K tokens 元数据
- Chromium 与 Camoufox 的 CDP 浏览器自动化，含反检测预设与会话恢复
- wabt WASM 反汇编、Frida/Ghidra/IDA 桥接、APK 静态分析与 jadx 反编译
- 热重载插件与 YAML 声明式工作流的自发现扩展注册表

## 适用场景

- 让 AI agent 抓包并重放 OAuth 流程
- 逆向混淆后的前端 bundle 或 CAPTCHA 挑战
- 对可疑 APK 做静态分诊与反编译
- 在 MCP 客户端间共享一个浏览器运行时 daemon

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L13: **A search-first, profile-aware reverse-engineering workspace for AI agents.**
> L60: - **Search-first, profile-aware.** The `search` profile loads about 3K tokens of tool metadata; the `full` profile 
> L119: **This is a Node.js service, not a browser library.** It runs over stdio or a local

## 星数曲线

```mermaid
xychart-beta
    title "vmoranv/jshookmcp 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2053 --> 2152
    line [2061, 2105, 2108, 2110, 2112, 2113, 2114, 2116, 2121, 2122, 2123, 2122, 2123, 2125, 2131, 2132, 2135, 2137, 2138, 2140, 2139, 2140, 2143, 2144]
```

2026-11-07 2,061 → 2026-12-07 2,144（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2df767a38c52` · [字段定义](../../DATASET.md)*
