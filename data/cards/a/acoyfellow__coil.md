# acoyfellow/coil

⭐ 45 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/acoyfellow/coil) · [官网](https://coil.coey.dev) · 个人维护

**每个对话线程一台云端电脑，供 agent 执行任务**

coil 是部署在 Cloudflare Workers 上的单 Worker 应用，每个对话线程是一个 Durable Object，内含 Pi agent 与一个容器，提供终端、WebKit 浏览器窗口和磁盘。用户与 agent 共享同一台电脑，支持暂停/分叉/压缩线程、子线程通信、定时循环任务。默认使用 Workers AI 模型，可接 AI Gateway 或 OpenAI/Anthropic 兼容网关。通过 MCP、REST API、脚本工具驱动。需 Cloudflare Workers Paid 账户与 Docker 部署，无桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个线程拥有独立容器：bash、git、node、python3 与 headed WebKit 浏览器（VNC 展示）
- MCP 服务器与 27 个工具：线程管理、文件读写、浏览器操作、线程暂停/分叉/压缩
- 按人设美元限额，展示每线程上下文与花费
- 支持加载 Pi 扩展，工具在线程容器内运行

## 适用场景

- 让 coding agent 在云端电脑上写代码、起服务、用浏览器验证
- 给 agent 派发带独立磁盘的子任务并等待结果
- 通过 MCP 或 REST 把线程能力接入自己的工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: coil is one Cloudflare Worker. Every thread is a Durable Object that runs a Pi agent and owns a Container. It insta
> L39: Once it is deployed, an agent can drive coil without the UI. One list of capabilities (`src/capabilities.ts`) drive
> L66: |**Models**|Workers AI by default. Add an AI Gateway or any OpenAI/Anthropic-compatible gateway for frontier models

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/coil 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-08", "2026-11-10", "2026-12-02"]
    y-axis "stars" 40 --> 46
    line [41, 42, 44, 45, 45]
```

2026-10-30 41 → 2026-12-02 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `44c4dd18ac63` · [字段定义](../../DATASET.md)*
