# Parassharmaa/agent-sandbox

⭐ 37 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Parassharmaa/agent-sandbox) · 个人维护

**给 AI agent 提供 WASM 沙箱代码执行环境的库**

基于 WASM 的可嵌入沙箱库，供 AI agent 安全执行命令与代码：内置 80+ CLI 工具、完整 shell 解释器（sh/bash，支持管道、变量、函数）、Boa JavaScript 运行时（ES2023+），HTTP 网络默认禁用并带 SSRF 防护、域名策略与速率限制，提供文件系统隔离与 fuel/timeout/memory 资源限制。AOT 预编译，冷启动 <13ms，无需 Docker/VM。提供 Rust 与 Node.js 绑定及多平台预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80+ 内置 CLI 工具与支持管道/变量/函数的 shell 解释器
- Boa JS 运行时（ES2023+），通过 node 命令或 execJs() API 使用
- 安全 HTTP 网络：SSRF 防护、域名黑白名单、速率限制，默认禁用
- AOT 预编译 WASM，冷启动 <13ms，资源与文件系统隔离

## 适用场景

- 让 agent 在沙箱内做代码分析、重构与 git 操作
- 沙箱化执行 agent 生成的 JavaScript 代码
- 带 SSRF 防护地安全调用外部 API
- 在隔离环境中运行多步 shell 脚本

## 场景标签

`Agent 框架` `编码 Agent` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: A secure, embeddable, WASM-based sandbox for AI agents. 80+ built-in CLI tools, a full shell interpreter, a JavaScri
> L45: - 80+ tools: cat, grep, find, sed, awk, jq, git, tar, zip, curl, seq, md5sum, and more
> L51: - Resource limits: fuel, timeout, memory

## 星数曲线

```mermaid
xychart-beta
    title "Parassharmaa/agent-sandbox 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-14", "2026-12-21"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-22 35 → 2026-12-21 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d807f621dace` · [字段定义](../../DATASET.md)*
