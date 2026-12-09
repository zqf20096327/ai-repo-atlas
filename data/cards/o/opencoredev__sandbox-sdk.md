# opencoredev/sandbox-sdk

⭐ 122 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/opencoredev/sandbox-sdk) · [官网](https://sandbox-sdk.app) · 组织维护

**给服务端 TypeScript 与 AI agent 提供统一沙箱代码执行 API**

为服务端 TypeScript 提供创建沙箱、运行命令、编辑文件、启动开发服务器并获取预览 URL 的统一 API，同一份代码可在 21 个云端 provider（E2B、Daytona、Vercel Sandbox、Upstash Box、Railway 等）、本地 Docker 或进程内 agentOS 上运行，切换 provider 只改一处 import。`sandboxTools` 可把沙箱转换为 agent 可调用的工具（run/读写文件/后台进程），提供 AI SDK、Mastra、OpenAI Agents SDK 与零依赖 MCP 适配，另带 CLI 与基准测试。需 Node.js 22+ 或 Bun 1.3+，不支持 edge runtime。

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

- 一份 TypeScript API 覆盖 21 个云端 provider、本地 Docker 与进程内 agentOS
- sandboxTools 将沙箱转为 agent 工具，注册的密钥不进入模型上下文
- 支持沙箱 pause/resume/snapshot、按 key 复用、生命周期事件与重试
- 内置 CLI（doctor/run/providers/mcp）与自定义 Provider 实现接口及一致性测试

## 适用场景

- 为 AI agent 提供隔离的代码执行环境（每用户/每会话一个沙箱）
- 在服务端统一管理多 provider 沙箱并按需切换
- 在本地 Docker 中运行不受信任代码后再迁移到云 provider

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Sandbox SDK gives your server-side TypeScript one API for creating sandboxes, running commands, editing files and s
> L64: `sandboxTools` turns a sandbox into tools an agent can call: `run`, `read_file`, `write_file`, `edit_file`, and bac

## 星数曲线

```mermaid
xychart-beta
    title "opencoredev/sandbox-sdk 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-09"]
    y-axis "stars" 109 --> 123
    line [110, 111, 113, 115, 116, 117, 118, 119, 120, 122, 122]
```

2026-11-10 110 → 2026-12-09 122（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `9a8db01336f4` · [字段定义](../../DATASET.md)*
