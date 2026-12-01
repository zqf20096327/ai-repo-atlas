# opencoredev/sandbox-sdk

⭐ 120 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/opencoredev/sandbox-sdk) · [官网](https://sandbox-sdk.app) · 组织维护

**为服务端 TypeScript 提供统一沙箱 API，覆盖多个云提供商**

Sandbox SDK 为服务端 TypeScript 提供单一 API 来创建沙箱、运行命令、读写编辑文件、启动开发服务器并获取预览 URL。同一代码可运行在 15 个云提供商（E2B、Daytona、Vercel Sandbox、Upstash Box、Railway 等）、本地 Docker 或 Node.js 进程内的 agentOS 上，切换提供商只需更改一处 import。提供 sandboxTools 将沙箱转为 agent 可调用的工具，支持 AI SDK、Mastra、OpenAI Agents SDK 等框架。需 Node.js 22+ 或 Bun 1.3+，不支持 edge 运行时；pause/snapshot 仅在支持的提供商上可用。README 标注处于早期访问阶段。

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

- 一个 API 支持 15 个云提供商，切换仅需改一处 import
- sandboxTools 将沙箱转为 agent 工具，注册的密钥不会到达模型
- 提供 memory() 进程内假沙箱用于测试，无需账号和 Docker
- 提供 Provider 接口与 runConformance 测试工具以接入自定义提供商

## 适用场景

- 为 AI agent 提供命令执行、文件编辑与预览服务的沙箱环境
- 在多个云沙箱提供商之间切换而无需重写代码
- 在本地 Docker 中运行沙箱代码以便开发测试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Sandbox SDK gives your server-side TypeScript one API for creating sandboxes, running commands, editing files and s
> L62: `sandboxTools` turns a sandbox into tools an agent can call: `run`, `read_file`, `write_file`, `edit_file`, and bac

## 星数曲线

```mermaid
xychart-beta
    title "opencoredev/sandbox-sdk 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-01"]
    y-axis "stars" 74 --> 124
    line [78, 88, 103, 105, 79, 108, 110, 111, 113, 115, 116, 117, 118, 119, 120, 120]
```

2026-10-29 78 → 2026-12-01 120（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0568e9f011c2` · [字段定义](../../DATASET.md)*
