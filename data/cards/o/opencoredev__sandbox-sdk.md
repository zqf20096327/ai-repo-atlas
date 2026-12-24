# opencoredev/sandbox-sdk

⭐ 124 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/opencoredev/sandbox-sdk) · [官网](https://sandbox-sdk.app) · 组织维护

**为服务端 TypeScript 提供统一沙箱 API，适配多提供商**

为服务端 TypeScript 应用提供创建沙箱、运行命令、编辑文件、暴露预览端口的单一 API；同一代码可切换 21 家云提供商（E2B、Daytona、Vercel Sandbox、Upstash Box 等）、本地 Docker 或进程内 agentOS，切换提供商只需改一处 import。提供 sandboxTools 将沙箱转为 agent 可调用的工具，适配 AI SDK、Mastra、OpenAI Agents SDK 及零依赖 MCP；附带 CLI 用于环境检查、命令执行与 MCP stdio 暴露。MIT 许可，npm 安装，需 Node.js 22+ 或 Bun 1.3+。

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

- 统一 API 覆盖 21 个沙箱提供商，切换只需改一处 import
- sandboxTools 将沙箱转为 agent 工具（run/读写文件/后台进程）
- 支持 pause/resume/snapshot 与按 key 复用沙箱
- 内置 CLI 与 MCP stdio，零额外包暴露沙箱

## 适用场景

- 给 AI agent 一个执行命令和编辑文件的隔离环境
- 为每个用户或会话分配独立沙箱并跨请求复用
- 在多个云沙箱提供商之间切换而改动代码最小
- 在本地 Docker 中运行不受信代码后再迁移到云提供商

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Sandbox SDK gives your server-side TypeScript one API for creating sandboxes, running commands, editing files and s
> L64: `sandboxTools` turns a sandbox into tools an agent can call: `run`, `read_file`, `write_file`, `edit_file`, and bac

## 星数曲线

```mermaid
xychart-beta
    title "opencoredev/sandbox-sdk 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 118 --> 126
    line [119, 120, 122, 123, 124, 123, 125, 124, 124]
```

2026-11-25 119 → 2026-12-24 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ba053556bad6` · [字段定义](../../DATASET.md)*
