# vmoranv/jshookmcp

⭐ 2,139 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/vmoranv/jshookmcp) · [官网](https://vmoranv.github.io/jshookmcp/) · 个人维护

**给 AI agent 的 JS 逆向工程 MCP 服务器，聚合 36 域工具**

面向 AI agent 的搜索优先逆向工程工作区，以单个 MCP 服务器聚合 735 个工具、覆盖 36 个领域，包括浏览器自动化（CDP/Camoufox）、网络拦截、JS 反混淆、WASM 反汇编（wabt）、Frida/Ghidra/IDA 桥接、进程内存取证与 APK 分析。通过 `search`→`workflow`→`full` 三级工具档案控制 token 消耗，支持 stdio 与 Streamable HTTP 两种传输、会话恢复与多 agent 状态隔离。需 Node.js 22.22.2+，默认开启可关闭的遥测。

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

- 单一 MCP 服务器聚合 735 个工具、36 个领域，search 档案约 3K token 元数据
- 覆盖浏览器自动化、网络 MITM、WASM 反汇编、Frida/Ghidra/IDA 桥接、APK 分析
- Streamable HTTP 会话恢复与按客户端隔离的浏览器状态
- 热重载插件、声明式 YAML 工作流与自动领域发现

## 适用场景

- 让 AI agent 反混淆并理解压缩后的前端 bundle
- 抓取并重放 OAuth/GraphQL 流量做逆向分析
- 对可疑 APK 做静态分诊与反编译
- 在活进程里 hook 函数、扫内存找凭据

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L13: **A search-first, profile-aware reverse-engineering workspace for AI agents.**
> L15: **Hook the page, capture the network, deobfuscate the bundle, disassemble the WASM, instrument the process — and le
> L119: **This is a Node.js service, not a browser library.** It runs over stdio or a local

## 星数曲线

```mermaid
xychart-beta
    title "vmoranv/jshookmcp 星数(近 24 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2054 --> 2147
    line [2089, 2092, 2095, 2061, 2105, 2108, 2110, 2112, 2113, 2114, 2116, 2121, 2122, 2123, 2122, 2123, 2125, 2131, 2132, 2135, 2137, 2138, 2140, 2139]
```

2026-10-31 2,089 → 2026-12-03 2,139（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b1c3524ffdbc` · [字段定义](../../DATASET.md)*
