# jnMetaCode/agency-orchestrator

⭐ 2,528 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/jnMetaCode/agency-orchestrator) · [官网](https://ao.aiolaola.com) · 个人维护 · 中文 README

**让多个 AI 角色自动组队协作，一句话产出完整方案的多智能体编排工具**

以 npm CLI、Web Studio（ao web）与 Electron 桌面客户端三种形态提供的多智能体编排工具：一句话或 YAML 定义工作流，引擎解析为 DAG 自动并行执行，276 个中文/184 个英文专业角色充当 system prompt，支持自动组队、验收标准（acceptance）、老板签字闸门、失败重试与断点续跑。内置 70 个工作流模板，产物落盘到 ao-output/。接入 20+ 家 API 与 9 种已登录编码 CLI 复用方式（10 种免 key），支持 Docker/NAS 部署与代理环境变量接管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 276 个中文专业角色 + 184 个英文角色，YAML 零代码定义工作流
- 一句话自动组队：AI 从全部角色中挑选专家并按 DAG 并行执行
- 10 种免 key 运行方式：复用已登录的 9 个编码 CLI + 本地 Ollama
- 支持验收标准核验、断点续跑（--resume）、意见返工（--feedback）与分享报告页

## 适用场景

- 一句话生成创业可行性分析、商业计划书、定价策略等多视角方案
- 把 PRD 和技术方案流水线式交给编程 Agent 落成代码项目
- 用 cron 定时让 AI 团队跑工作流并推送到钉钉/飞书/企业微信
- 在 Cursor/Claude Code 等编程工具里直接调用工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L112: **Agency Orchestrator = 让多个 AI 专家各干各的，最后汇总。相当于一个人 vs 一个团队。**
> L129: npm install -g agency-orchestrator
> L222: > 统计口径（以源码为准）：**免 key** = 复用已登录订阅的 9 个编码 CLI（Claude Code / Antigravity / Copilot / Codex / OpenClaw / Hermes / Cod

## 星数曲线

```mermaid
xychart-beta
    title "jnMetaCode/agency-orchestrator 星数(近 24 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2391 --> 2540
    line [2428, 2403, 2456, 2460, 2464, 2468, 2467, 2468, 2471, 2475, 2477, 2481, 2487, 2489, 2490, 2493, 2500, 2505, 2506, 2509, 2512, 2517, 2519, 2528]
```

2026-11-02 2,428 → 2026-12-05 2,528（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d34c0c3d7328` · [字段定义](../../DATASET.md)*
