# humanfia/humanize

⭐ 532 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/humanfia/humanize) · [官网](https://humanfia.ai/humanize/) · 个人维护

**给编码 agent 的流程调度基础设施：管理环境、预算与记录**

Humanize（hmz）定位为运行 coding agent 流程的基础设施：一个 flow 是 Python 程序，声明向哪些 nous（harness+账号+模型+effort）发起请求；Humanize 负责调度这些请求，为本机、SSH、容器或集群中的 agent 提供工作环境，统一预算控制，并保留可恢复、可追踪的运行记录。自身不附带任何 flow，flow 从 flowverse 安装或用 Python 与 hmz.toml 自行编写。提供 CLI（uv 安装）与 Desktop 桌面版，支持 DeepSeek/Kimi/litellm 附加后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调度多个 nous（harness+账号+模型+effort），含重试与逐级回退
- 环境驱动支持本机、SSH、Docker、Slurm 及自定义驱动
- 统一预算控制与可恢复、可追踪的运行记录
- 提供 Desktop（macOS/Windows 安装包）与 CLI 两种形态

## 适用场景

- 用一个 flow 在多台机器上批量驱动编码 agent 执行任务
- 为 agent 运行设置统一预算并保留可恢复记录
- 在仓库终端里与编码 agent 对话并发起流程任务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Humanize is infrastructure, not a flow. A flow is a Python program that says what to ask and of
> L8: whom; Humanize is what it runs on. It schedules the many different nous a flow asks for -- a
> L9: nous is a harness, an account, a model and an effort -- gives each agent an environment to work
> L17: done by one model in one session, so what Humanize is built around is the scheduling: many

## 星数曲线

```mermaid
xychart-beta
    title "humanfia/humanize 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 402 --> 542
    line [413, 414, 418, 423, 428, 436, 439, 444, 445, 446, 449, 452, 458, 463, 467, 471, 509, 514, 520, 523, 529, 531, 531]
```

2026-11-19 413 → 2026-12-18 531（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b79eeaaa902` · [字段定义](../../DATASET.md)*
