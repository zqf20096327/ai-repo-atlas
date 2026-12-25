# vmoranv/jshookmcp

⭐ 2,184 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/vmoranv/jshookmcp) · [官网](https://vmoranv.github.io/jshookmcp/) · 个人维护 · 中文 README

**面向 AI agent 的 JS 逆向工程 MCP 服务器，聚合 735+ 工具**

一个 MCP 服务器，将浏览器自动化（Chromium/Camoufox 经 CDP）、网络拦截（MITM 代理、HTTP/2、WebSocket）、JS 去混淆、WASM 反汇编（wabt）、进程内存取证、Frida/Ghidra/IDA 桥接、APK 分析等 38 个域的工具集中到一个入口。通过 search/workflow/full 三档工具配置控制 token 消耗：search 档约 3K token 元数据，full 档暴露全部 841 个工具。支持 stdio 与 Streamable HTTP 两种传输，会话断线后可恢复激活域与浏览器状态。遥测默认开启，需环境变量关闭。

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

- search→workflow→full 三档工具配置控制 token 成本
- Chromium/Camoufox CDP 自动化，含反检测预设与显式输入验证码求解
- WASM 反汇编、Frida/Ghidra/IDA 桥接、硬件断点等原生逆向能力
- Streamable HTTP 会话断线恢复与多 agent 状态隔离

## 适用场景

- 让 AI agent 帮我分析压缩混淆的前端代码包
- 逆向验证码挑战或 OAuth 流程并回放
- 对可疑 APK 做静态分诊与反编译
- 用 Frida 桥 hook 运行中进程的函数

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L13: **A search-first, profile-aware reverse-engineering workspace for AI agents.**
> L15: **Hook the page, capture the network, deobfuscate the bundle, disassemble the WASM, instrument the process — and le
> L60: - **Search-first, profile-aware.** The `search` profile loads about 3K tokens of tool metadata; the `full` profile 

## 星数曲线

```mermaid
xychart-beta
    title "vmoranv/jshookmcp 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2126 --> 2189
    line [2131, 2132, 2135, 2137, 2138, 2140, 2139, 2140, 2143, 2144, 2145, 2150, 2154, 2155, 2156, 2160, 2166, 2174, 2175, 2177, 2179, 2181, 2182, 2181, 2184]
```

2026-11-26 2,131 → 2026-12-25 2,184（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21d7c4bde502` · [字段定义](../../DATASET.md)*
