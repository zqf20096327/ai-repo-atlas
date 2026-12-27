# atrislabs/atris

⭐ 72 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**给编码 agent 团队提供跨会话共享记忆与任务管理的 CLI**

以 npm CLI 形式发布的 agent 工作层：在仓库内生成 atris/ 目录（MAP.md 地图、TODO 任务、日志、wiki、技能），所有编码 agent（Claude Code、Codex、Cursor 等）在开工前读取同一份纯文件记忆，实现跨会话与多 agent 的状态延续。提供任务认领/验收流程、autopilot 连续派工、本地或云端 run 引擎选择，高风险操作等待人工确认。基础命令无需账号；云同步、发布与集成功能需 atris login。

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

- atris/ 纯文件记忆（地图/任务/日志/wiki），多 agent 共享并经 git 审阅
- 任务系统带验证命令与 proof 机制，工作需人工 accept
- autopilot 与 member run 可持续派发任务并指定 --engine
- atris aeo scan 检测答案引擎对站点的可读性并生成 llms.txt

## 适用场景

- 让多个编码 agent 会话之间接续未完成的任务
- 团队用 git 管理和审阅 agent 的项目记忆
- 给 agent 设置带验证命令的任务并人工验收结果

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: It adds an `atris/` folder to your repo that every coding agent reads before it works: a map of the code, a task lis
> L138: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plai

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-28 71 → 2026-12-27 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b1e9359313e7` · [字段定义](../../DATASET.md)*
