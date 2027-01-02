# BerriAI/moyai

⭐ 386 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/BerriAI/moyai) · 组织维护

**自托管的编码 agent 后台运行平台，编排多种 coding harness**

在自建 Kubernetes 集群的隔离沙箱中运行 Claude Code、Codex、OpenCode 等 coding harness，会话经 Temporal 持久化执行，支持从 Web、Slack、Teams、webhook 或定时自动化发起任务，每个模型调用携带用户/团队/会话/trace 归因。也支持单机本地运行（Node.js 22+，无需 Docker/K8s/数据库），通过 LiteLLM 网关或 Anthropic/OpenAI 密钥接入模型。MIT 许可，TypeScript 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单平台运行多种 harness，线程中途可用 !harness / !model 切换
- 会话基于 Temporal 后台执行，断连后从最后提交事件恢复
- 每个会话独立沙箱，带 shell、git 与工作区 checkpoint
- 通过 LiteLLM、Okta/Entra ID SSO 接入自有模型与凭据

## 适用场景

- 团队在 Slack/Teams 里发起后台编码任务并归因到人
- 让长时编码会话在集群沙箱中持久运行、断线可恢复
- 统一管理多种 coding agent harness 与模型凭据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### Self-hosted coding agents for background work.
> L5: Moyai runs coding harnesses (**Claude Code, Codex, Hermes, OpenCode, Pi, GitHub Copilot, and custom ACP harnesses**)

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/moyai 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 357 --> 388
    line [359, 360, 362, 365, 368, 369, 370, 376, 377, 379, 378, 379, 381, 382, 386, 386]
```

2026-12-03 359 → 2027-01-02 386（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `99a8298ddafe` · [字段定义](../../DATASET.md)*
