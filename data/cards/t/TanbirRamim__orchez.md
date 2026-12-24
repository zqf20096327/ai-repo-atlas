# TanbirRamim/orchez

⭐ 6 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/TanbirRamim/orchez) · [官网](https://orchez.tanbirramim.com) · 个人维护

**编排多 agent 团队在共享看板上协作完成开发者任务**

开源的 AI agent 编排 CLI/Web 工具：用户描述任务后，Orchez 提出一组 agent 并为每个生成可编辑的 job card（职责、规则、交接对象、完成标准），agent 在共享看板上领取任务、互发消息、互相评审并返工，各自在独立 git worktree 工作，结果合并到统一文件夹。默认通过 Claude Code 订阅调用，也支持 Codex、Gemini、Ollama、各 API 提供商及无 AI 的 demo 模式。仅本地运行，自我声明处于早期阶段（0.2），不保证结果质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 团队自动提议，job card 在运行前与运行中均可编辑
- 每个 agent 在独立 git worktree 工作，结果合并到 main/ 文件夹
- CLI 与 Web UI 共享 SQLite 状态，可暂停、插话、增删 agent 后继续
- 订阅调用有安全规则：不读取登录令牌、默认禁 shell、环境变量清洗

## 适用场景

- 把一个开发任务拆给多个 AI agent 并行完成并互相评审
- 用 Claude Code 等订阅编排 agent 团队而不额外付 API 费
- 查看每次运行中谁做了什么、评审与返工的全过程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: You write what you want done. Orchez proposes a small team of AI agents and writes a job card for each one: what it 
> L94: |Provider|How you pay|State|

## 星数曲线

```mermaid
xychart-beta
    title "TanbirRamim/orchez 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-21 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4e90dd2e2e28` · [字段定义](../../DATASET.md)*
