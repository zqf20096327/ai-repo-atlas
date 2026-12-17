# marcoappio/encephalon

⭐ 95 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/marcoappio/encephalon) · [官网](https://github.com/isaachinman/encephalon) · 个人维护

**给 coding agent 提供随 Git 持久化的本地知识记忆**

为编码 agent 提供仓库本地持久知识记录的工具：知识以 JSON 文件形式存在 Git 中随代码提交合并，配套可重建的 SQLite 全文索引提供 CLI 与同步 JavaScript API 进行搜索、添加与展示。记录按 decision/architecture/convention 等类型组织，采用追加式与 supersedes 机制表达知识更新，无账号、无遥测、无运行时网络访问。要求 Node.js 24.22.1+，仅支持仓库根安装的 npm 布局，不支持 Workspace 本地安装与 Yarn Plug'n'Play。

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

- 知识记录以 Git 可合并的 JSON 存储，SQLite 索引可随时重建
- supersedes 机制管理知识更替，多 agent 并发时可保留分叉 head 并在 CI 验证
- 零运行时依赖、无遥测、无运行时网络访问
- 提供 CLI 与同步 JS API，init 可写入 AGENTS.md/CLAUDE.md 指引块

## 适用场景

- 记录架构决策与编码约定供后续任务中的 agent 检索
- 多个 agent/贡献者并行工作时的知识合并与冲突治理
- 在不联网、不依赖托管服务的前提下给项目维护可复现工作流知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Encephalon gives coding agents durable, repository-local knowledge. Small JSON records travel with your code in Git;
> L7: Use it for decisions, architecture, conventions and repeatable workflows that would otherwise be lost between tasks.

## 星数曲线

```mermaid
xychart-beta
    title "marcoappio/encephalon 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-12-16 95 → 2026-12-17 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `40cd38ddfc0c` · [字段定义](../../DATASET.md)*
