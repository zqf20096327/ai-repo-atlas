# isaachinman/encephalon

⭐ 93 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/isaachinman/encephalon) · [官网](https://github.com/isaachinman/encephalon) · 个人维护

**为编码 agent 提供随 Git 存储的可检索本地知识库**

npm 包形式的 CLI 与同步 JavaScript API：知识以 JSON 记录随代码提交进 Git，SQLite 全文索引作为一次性缓存提供检索。记录按 kind/subject 组织，支持 supersede 追加式更新、分支合并冲突的 validate 处理，init 会向 AGENTS.md/CLAUDE.md 写入可逆指令块引导 agent 使用。无账号、遥测、嵌入模型、后台进程或运行时网络访问；语料上限 1,000 条记录、8 MiB。要求 Node.js 24.22.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 知识记录以 Git 可合并的 JSON 存储，索引缓存可随时重建
- supersede 机制与 validate --allow-divergent-heads 支持多 agent 并发协作
- 提供 CLI（add/search/show/gather/validate 等）与同步 JS API 两套接口
- 零运行时依赖、无网络访问、无嵌入模型

## 适用场景

- 让编码 agent 在多次任务间保留项目决策与架构约定
- 多个 agent 或贡献者并行工作时的团队知识共享
- 以纯文本可控方式存储 agent 可检索的项目上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Encephalon gives coding agents durable, repository-local knowledge. Small JSON records travel with your code in Git;
> L20: `init` creates up to three baseline records, prepares the cache and adds a reversible managed block to root `AGENTS

## 星数曲线

```mermaid
xychart-beta
    title "isaachinman/encephalon 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-03"]
    y-axis "stars" 90 --> 132
    line [128, 129, 128, 105, 101, 96, 95, 94, 93, 93]
```

2026-10-31 128 → 2026-12-03 93（-35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `01f4b5ec9463` · [字段定义](../../DATASET.md)*
