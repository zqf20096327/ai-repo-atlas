# argon-lab/argon

⭐ 182 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/argon-lab/argon) · [官网](https://argonlabs.tech) · 组织维护

**给 AI agent 提供可合并/回滚的 MongoDB 沙箱数据库**

为每次 agent 运行提供一个从源数据 fork 出的真实 MongoDB 数据库沙箱，agent 通过任意驱动或 MCP 服务器写入，产生可审查的 diff；用户可将变更作为数据 pull request 合并、丢弃或撤销。底层实现类 Git 的分支、diff、合并、时间旅行与 pin 机制，支持从 MongoDB Atlas（含免费 M0）或自有副本集导入数据并在线跟随变更、写回审查后的修改。通过 Homebrew/npm/PyPI 分发，提供 CLI、本地 Web 控制台、REST API、Python SDK 与 LangGraph 适配器。不支持分片集群。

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

- 每次 agent 运行获得一个真实的 MongoDB 沙箱数据库（支持 pymongo/mongoose/mongosh/事务）
- 变更以 diff 形式捕获，可审查、合并、撤销或丢弃，合并前校验唯一索引冲突与前后镜像
- MCP 服务器提供 14 个工具，支持 --disable-tools/--read-only 的 human-in-the-loop 配置
- 底层实现类 Git 机制：branch/diff/merge/time-travel/pin

## 适用场景

- 让 agent 在隔离沙箱中写数据库，合并前人工审查变更
- 从 MongoDB Atlas 数据 fork 出测试沙箱供 agent 使用
- 需要撤销或回溯 agent 数据库写入的场景

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L15: **Give every agent run its own real MongoDB database, forked from your data.
> L184: ## For AI agents
> L187: claude mcp add argon -- argon mcp        # 14 tools: sandbox, diff, merge, undo, pins

## 星数曲线

```mermaid
xychart-beta
    title "argon-lab/argon 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 175 --> 183
    line [176, 177, 178, 179, 180, 181, 182, 182]
```

2026-11-06 176 → 2026-12-06 182（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `55b0e93815a3` · [字段定义](../../DATASET.md)*
