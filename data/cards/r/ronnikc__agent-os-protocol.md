# ronnikc/agent-os-protocol

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ronnikc/agent-os-protocol) · [官网](https://agent-os-protocol.com) · 个人维护

**协调多个 AI 编码 agent 的本地控制平面与协议层**

定位为用 AI 编码 agent 舰队构建软件的协调层：提供本地浏览器控制平面（Panel）启动/监控 agent，通过 lobby 的 boss agent、floor control、任务移交与共享记忆实现 agent 间协作；内置 142 个专家 agent、142 个技能、31 个团队预设，经适配器驱动 Claude Code / Codex / Gemini CLI 或直接调用 Anthropic / OpenAI / Gemini API（自带 key，带故障转移）。含 Git worktree 隔离、SQLite WAL 持久化、成本归因与 A/B 评测。桌面版捆绑 Node 22，无需 Docker；Apache-2.0。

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

- 142 个专家 agent 与 31 个团队预设，支持 /train 自定义领域专家
- 通过适配器驱动 Claude Code / Codex / Gemini CLI，并支持 Anthropic/OpenAI/Gemini API 直连与故障转移
- per-task Git worktree 隔离、结构化 Task DAG 与运行追踪/成本归因
- Tauri v2 桌面安装器捆绑 Node 22，零 Docker 零 CLI

## 适用场景

- 用多个专门 agent 并行处理后端/前端/测试/安全等编码任务
- 自托管 lobby 跨机器协调 agent 舰队开发
- 在浏览器面板中规划、审查和接管 agent 的编码工作
- 通过 MCP 服务器让外部运行时调用 lobby 工具

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L37: Agent OS Protocol is a coordination layer for building software **with fleets of AI coding
> L48: - **Runtime freedom** — drive **Claude Code CLI**, **Codex CLI**, and **Gemini CLI** through a
> L54: It is **local-first** (works with no remote services), **provider-neutral**, and

## 星数曲线

```mermaid
xychart-beta
    title "ronnikc/agent-os-protocol 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 15, 15]
```

2026-12-20 11 → 2027-01-02 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ccc8430064b6` · [字段定义](../../DATASET.md)*
