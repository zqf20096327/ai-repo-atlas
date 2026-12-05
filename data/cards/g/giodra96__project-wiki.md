# giodra96/project-wiki

⭐ 43 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/giodra96/project-wiki) · 个人维护

**为 AI 编码 agent 提供持久可溯源项目记忆的技能**

一个 IDE 中立的 agent 技能（Agent Skills 格式），在仓库的 .project-wiki/ 目录内维护 agent 可读的知识库：需求、决策（ADR）、变更记录（CR）与技术知识各有永久 ID 并与源码路径双向链接。采用渐进披露机制，agent 从 INDEX.md 出发只加载最小相关文档集以保护上下文窗口。提供 init/scan/update/sync/maintain 七种模式，维护阶段先做确定性结构校验再做语义检查。以文件复制方式安装，帮助脚本仅需 Python 标准库。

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

- 需求/ADR/CR 与源码路径的双向可追溯链接
- INDEX.md 渐进披露，按需加载最小文档集保护上下文窗口
- maintain 模式先确定性结构校验再 agent 语义检查
- auto-sync 默认开启，agent 改码后自动更新文档与溯源

## 适用场景

- 让编码 agent 在新会话中直接 recalled 项目架构与历史决策
- 把会议纪要和聊天记录整理成结构化项目文档
- 手动改码后让 agent 对齐 wiki 与仓库实际状态
- 团队通过 Git 共享项目知识库给所有成员的 agent

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: Project Wiki is an IDE-neutral agent skill for creating and maintaining an agent-readable knowledge base in `.proje
> L31: The wiki is designed for **progressive disclosure**: agents start at one short index, follow the smallest relevant 
> L165: 3. **Active Agent Engine (Preflight, Auto-Update, Ingestion, `sync`, `maintain`)**:

## 星数曲线

```mermaid
xychart-beta
    title "giodra96/project-wiki 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-05"]
    y-axis "stars" 38 --> 44
    line [40, 39, 40, 42, 43]
```

2026-11-02 40 → 2026-12-05 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `b1644e6e74b4` · [字段定义](../../DATASET.md)*
