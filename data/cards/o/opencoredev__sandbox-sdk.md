# opencoredev/sandbox-sdk

⭐ 122 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/opencoredev/sandbox-sdk) · [官网](https://sandbox-sdk.app) · 组织维护

**给 TypeScript 开发者的多后端沙箱统一 API**

面向服务端 TypeScript 的沙箱 SDK：一个 API 覆盖创建沙箱、运行命令、读写编辑文件、启动开发服务器并获取预览 URL，可切换 21 个云端提供方（E2B、Daytona、Vercel Sandbox、Upstash Box 等）、本机 Docker 或 Node.js 进程内实现，切换仅需改一处 import。提供 sandboxTools 将沙箱暴露为 agent 可调用工具，支持 AI SDK、Mastra、OpenAI Agents SDK 与 MCP；附 CLI 用于环境检查、命令执行与通过 MCP 暴露沙箱。需 Node.js 22+ 或 Bun 1.3+，不支持 edge 运行时；pause/snapshot 仅在支持该能力的提供方上可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 TypeScript API 操作沙箱，切换提供方只改一处 import
- 支持 21 个云端提供方、本机 Docker 与进程内 memory 沙箱
- sandboxTools 将沙箱转为 agent 工具，注册的密钥不会传给模型
- 内置 CLI 并可通过 MCP stdio 暴露沙箱

## 适用场景

- 为 AI agent 的代码执行提供可切换后端的沙箱环境
- 为每个用户或会话分配隔离沙箱并生成预览 URL
- 本地用 Docker 开发，之后迁移到云端沙箱提供方

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Sandbox SDK gives your server-side TypeScript one API for creating sandboxes, running commands, editing files and s
> L64: `sandboxTools` turns a sandbox into tools an agent can call: `run`, `read_file`, `write_file`, `edit_file`, and bac

## 星数曲线

```mermaid
xychart-beta
    title "opencoredev/sandbox-sdk 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 75 --> 126
    line [105, 79, 108, 110, 111, 113, 115, 116, 117, 118, 119, 120, 122, 122]
```

2026-11-02 105 → 2026-12-05 122（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f9f8b140a207` · [字段定义](../../DATASET.md)*
