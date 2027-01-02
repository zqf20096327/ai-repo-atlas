# vmoranv/jshookmcp

⭐ 2,204 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/vmoranv/jshookmcp) · [官网](https://vmoranv.github.io/jshookmcp/) · 个人维护 · 中文 README

**面向 AI agent 的 JS 逆向工程 MCP 服务器，聚合 36 域工具**

以 MCP 服务器形式发布的前端逆向工程工作区，供 AI agent 调用：覆盖浏览器自动化（CDP、反检测预设、显式输入验证码求解）、网络拦截（MITM 代理、HTTP/2、WebSocket、Burp 桥）、JS 去混淆、WASM 反汇编（wabt）、Frida/Ghidra/IDA 桥、APK 分析、进程与内存取证等 36-38 个域。通过 search/workflow/full 三档工具配置控制上下文开销（search 约 3K tokens）。需要 Node.js 22.22.2+，以 stdio 或本地 Streamable HTTP 运行；默认开启可关闭的遥测（OTLP 外发）。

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

- 三档工具配置：search（约 3K tokens 元数据）→ workflow → full（全部工具）
- Chromium/Camoufox 浏览器自动化与反检测、显式输入验证码求解
- WASM 反汇编、Frida/Ghidra/IDA 桥、APK 静态分诊与 jadx 反编译
- Streamable HTTP 会话恢复：重连后还原域激活与浏览器状态

## 适用场景

- 让 agent 抓取并分析压缩混淆的前端代码包
- 抓取并重放 OAuth/GraphQL 网络流程
- 逆向 WASM 加密例程并生成 hook
- 对可疑 APK 做静态分诊与反编译

## 场景标签

`浏览器自动化` `网络安全` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: **A search-first, profile-aware reverse-engineering workspace for AI agents.**
> L15: **Hook the page, capture the network, deobfuscate the bundle, disassemble the WASM, instrument the process — and le
> L119: **This is a Node.js service, not a browser library.** It runs over stdio or a local

## 星数曲线

```mermaid
xychart-beta
    title "vmoranv/jshookmcp 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2134 --> 2209
    line [2140, 2143, 2144, 2145, 2150, 2154, 2155, 2156, 2160, 2166, 2174, 2175, 2177, 2179, 2181, 2182, 2181, 2184, 2186, 2188, 2192, 2197, 2202, 2203, 2203]
```

2026-12-04 2,140 → 2027-01-02 2,203（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `355108cdc375` · [字段定义](../../DATASET.md)*
