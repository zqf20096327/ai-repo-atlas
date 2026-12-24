# N0xMare/handz

⭐ 4 · Zig · MIT · 推送 2026-12-24 · [GitHub](https://github.com/N0xMare/handz) · 个人维护

**Zig 编写的轻量 agent 运行框架，提供 CLI/守护进程/ACP/MCP 多形态**

以纯 Zig 0.17.1（仅 std）实现、MIT 许可的 agent harness，同时提供可复用的 sans-IO 库（Zig 模块、C ABI libhandz、WASM）与单一原生二进制 hz（macOS/Linux）。核心机制包括统一 prompt 契约与单一 bash 工具、可编辑 transcript.json 会话与篡改检测、两级虚拟内存与预算计量（--max-turns/--max-cost）、零 SDK 的多提供商线协议支持，以及 CLI、hz serve 守护进程、hz acp 编辑器接口、hz mcp 服务器等组合形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商零 SDK 原生线协议支持（OpenAI Responses、Anthropic Messages、OpenAI 兼容端点）
- 两级虚拟内存与预算计量：大工具输出逐出为文件指针、强制 turns/cost 上限
- 单一二进制包含 CLI、HTTP/AF_UNIX 守护进程、ACP、MCP 服务器，支持编译期裁剪
- 预编译二进制 669 KiB–1.60 MiB，冷启动 2.05 ms，峰值 RSS 3.40 MiB

## 适用场景

- 在本地或服务器上运行与模型提供商交互的编码 agent 会话
- 将 agent harness 以 C ABI 或 WASM 形式嵌入自有程序
- 通过 MCP/ACP 接入编辑器与其他 agent 工具链

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: A lightweight agent harness in Zig designed for speed, efficiency, and simplicity.
> L11: - **Multi-provider with zero SDKs:** Native wire support for OpenAI Responses (SSE + WebSocket live steering; OpenA
> L13: - **Composable surfaces in one binary:** Includes CLI, HTTP/SSE/`AF_UNIX` daemon (`hz serve`), editor ACP (`hz acp`

## 星数曲线

```mermaid
xychart-beta
    title "N0xMare/handz 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d1b0ffc3c9b0` · [字段定义](../../DATASET.md)*
