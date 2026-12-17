# wink-run/tokenbank

⭐ 111 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/wink-run/tokenbank) · [官网](https://tokenbank.wink.run) · 组织维护 · 中文 README

**本地 LLM 网关：统一管理 agents 与模型的请求、路由与用量**

Token Bank 是一个部署在本机的 AI 网关：为模型请求与 agent 任务提供统一 API 与密钥，支持按任务类型设置路由优先级与回退、记录每次调用的 token 用量与成本。桌面版（Electron，Mac/Windows）、CLI 模式（Linux，npm 安装后 Node 运行）与 Docker 容器化部署均可运行；可一键接入 Claude Code、Codex CLI、Cursor 等已安装工具，并通过社区 P2P 网络共享 agent 换取积分。核心限制：任务默认在托管设备上执行，跨设备需同账号审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一网关 URL 与密钥，OpenAI 兼容客户端直接接入
- 智能路由：本地资源优先、按任务选择回退，节省 API 开销
- Agent API 通过 harness_id 调度本地/外部/社区 agent，支持同步、后台任务与流式
- 按设备/应用/模型过滤的 token 用量与成本追踪

## 适用场景

- 把散落在多台设备上的模型与 agent 统一接到自己的应用里
- 在本地模型空闲时优先用本地资源降低 API 花费
- 追踪各工具的 token 消耗并按请求排查成本
- 把自有 agent 发布给团队或社区使用

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One API for the AI scattered across your devices**
> L125: ## Agent gateway: one key for models and agents (0.7.0)
> L205: A model gateway only covers the bottom layer. Token Bank builds every layer from execution to distribution, so you

## 星数曲线

```mermaid
xychart-beta
    title "wink-run/tokenbank 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-17"]
    y-axis "stars" 108 --> 113
    line [111, 110, 109, 110, 111, 112, 111, 111]
```

2026-11-18 111 → 2026-12-17 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `db84f541f057` · [字段定义](../../DATASET.md)*
