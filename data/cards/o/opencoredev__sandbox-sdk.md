# opencoredev/sandbox-sdk

⭐ 124 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/opencoredev/sandbox-sdk) · [官网](https://sandbox-sdk.app) · 组织维护

**给服务端 TypeScript 与 agent 提供统一沙箱代码执行 API**

面向服务端 TypeScript 开发者与 AI agent 开发者的沙箱 SDK：用一个 API 在 21 个云沙箱提供商（E2B、Daytona、Vercel Sandbox、Upstash Box、Railway 等）、本地 Docker 或进程内 agentOS 上创建沙箱、运行命令、读写文件并暴露预览 URL，切换提供商只需更改一处 import。提供 sandboxTools 将沙箱转化为 agent 可调用工具，支持 Vercel AI SDK、OpenAI Agents SDK、Mastra 及 MCP；自带 CLI 与测试用内存沙箱。要求 Node.js 22+ 或 Bun 1.3+，不支持 edge 运行时。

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

- 同一代码可在 21 个云提供商、本地 Docker 或进程内 agentOS 运行，切换只需改一处 import
- sandboxTools 将沙箱暴露为 agent 工具，注册的密钥不会传给模型
- 支持 MCP 暴露沙箱，内置 doctor/providers/run/mcp CLI
- 支持沙箱暂停、恢复、快照、按 key 复用与生命周期事件

## 适用场景

- 为 AI agent 提供可运行命令与编辑文件的隔离沙箱
- 在多个沙箱云服务商之间切换而不改业务代码
- 本地 Docker 中运行不受信代码并保留迁移到云的路径
- 通过 MCP 将沙箱能力暴露给支持 MCP 的客户端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Sandbox SDK gives your server-side TypeScript one API for creating sandboxes, running commands, editing files and s
> L64: `sandboxTools` turns a sandbox into tools an agent can call: `run`, `read_file`, `write_file`, `edit_file`, and bac

## 星数曲线

```mermaid
xychart-beta
    title "opencoredev/sandbox-sdk 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 117 --> 126
    line [118, 119, 120, 122, 123, 124, 123, 125, 124, 124]
```

2026-11-24 118 → 2026-12-23 124（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `a1595106894c` · [字段定义](../../DATASET.md)*
