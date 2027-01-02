# funkyhq/funky

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/funkyhq/funky) · [官网](https://funky.dev) · 组织维护

**给 AI agent 的大规模并行批处理运行引擎**

以 Docker Compose 交付的服务：用户定义 agent 配置与沙箱环境，把长时任务以 session 形式并行投递到无状态 worker 上执行；每步作为追加日志写入 Postgres，worker 被杀（SIGKILL/OOM/部署）后由新 worker 从日志恢复，不重复副作用。提供 Web 控制台与 Bearer 认证的 REST API，支持任务列表/取消、按 session 的 token 与运行时长统计、使用量 webhook 外发（HMAC 签名、至少一次投递）、多模型厂商并存路由、E2B 沙箱内的包安装与资源配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- session 步骤以 append-only 日志存于 Postgres，worker 宕机可从日志恢复
- docker compose --scale worker=N 横向扩缩，认领机制即调度
- 一次部署并存 Anthropic/OpenAI/Google/Together/xAI 多厂商推理，经 Vercel AI SDK 走厂商中立端口
- 按 session 输出 token 与 runtimeSeconds 用量，可经签名 webhook 外部计量

## 适用场景

- 批量并行运行长时 agent 工作负载并在宕机后续跑
- 通过 API 把任务丢给 agent 队列，稍后轮询取回日志
- 跨多个模型厂商混合运行不同 session 并统一计量用量

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: The batch engine for AI agents.
> L9: Define your agents, give them sandboxed environments, and send them work. Funky runs
> L151: A config's `inference.provider` picks the vendor that serves it. At boot the worker wires

## 星数曲线

```mermaid
xychart-beta
    title "funkyhq/funky 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [29, 28, 28]
```

2026-12-04 29 → 2027-01-02 28（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e8e3b3d0f975` · [字段定义](../../DATASET.md)*
