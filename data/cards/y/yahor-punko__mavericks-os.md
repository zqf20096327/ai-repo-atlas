# yahor-punko/mavericks-os

⭐ 236 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/yahor-punko/mavericks-os) · 个人维护

**为 Claude Code 子代理提供跨会话状态与多仓库任务编排**

面向使用 Claude Code 运行 agent 驱动开发的操作者与小型团队：以版本化产物（BACKLOG.md、TASK_STATUS.md、PROCESS_STATE.json）持久化项目状态，使会话重启后从文件而非聊天记录恢复上下文；通过角色化子代理（developer、QA、UX、security、architect 等）路由工作，提供 pre-commit 校验器阻断积压/任务状态不同步的提交，并从单一控制仓库协调多仓库任务。安装经 curl 脚本或 git clone 加 node 脚本引导；依赖 Node.js 20+、Claude CLI 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化产物承载跨会话状态，可 diff 的决策历史
- pre-commit 校验器阻断积压/任务状态漂移（exit 2）
- 从单一控制仓库声明多仓库任务目标的多仓库协调
- curl 一键 demo 与 node 脚本引导到已有项目

## 适用场景

- 在多仓库项目中用 Claude Code 长期推进任务积压
- 让 agent 会话中断后从文件恢复上下文继续工作
- 在提交前自动检测积压与任务状态不同步

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Mavericks persists project state across sessions, routes work through
> L82: |Role-specialised execution & review|❌|❌|⚠️ manual assignment|✅ spec'd sub-agent roles (developer, QA, UX, security
> L134: - Node.js 20+

## 星数曲线

```mermaid
xychart-beta
    title "yahor-punko/mavericks-os 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 123 --> 246
    line [133, 143, 151, 159, 161, 167, 170, 173, 168, 172, 176, 178, 189, 198, 203, 214, 219, 226, 231, 234, 235, 232, 229, 230, 233, 231, 236]
```

2026-11-26 133 → 2026-12-25 236（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `937afb001e76` · [字段定义](../../DATASET.md)*
