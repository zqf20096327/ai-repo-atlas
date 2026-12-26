# surferttt/RepoForge

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/surferttt/RepoForge) · 个人维护 · 中文 README

**面向开源仓库维护与代码修复的多 Agent 工程平台**

将 GitHub Issue 排障、代码检索、补丁复现、PR 评审与人工审批收口为一条工作流：三路分治检索（实时代码/混合 RAG/经验记忆）、Git Worktree 沙箱内多 Agent 协作、五层安全刹车与 ActionDraft 人工审批写边界、不可变 AuditLog，配 Next.js 可观测工作台与双层 Eval 回归门禁，并支持将运行轨迹转换为 SFT/DPO/GRPO 训练格式。后端 FastAPI + CLI，前端 Next.js，附带基准脚本与 docker-compose 编排文件。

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

- 写操作一律先生成 ActionDraft 经人工审批，全量写入不可变 audit_logs
- 三路检索显式标注 retrieval_status（full/degraded）与证据不足拒答信号
- B1/B2/B3 基准与固定评测集回归报告由仓库内脚本落盘
- MCP 客户端延迟加载与两层上下文压缩

## 适用场景

- 对开源仓库的 Issue 做多 Agent 排障与补丁修复
- 为 Agent 系统搭建带人工审批的写操作安全边界
- 对 RAG 与 Agent 管道做固定评测集回归门禁
- 将 Agent 排障轨迹转换为后训练数据格式

## 场景标签

`多智能体` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 面向开源仓库维护与代码修复的可控多 Agent 工程平台（端到端工程落地版）
> L113: |2|**MCP 客户端延迟加载与两层上下文压缩**|`backend/app/tools/deferred_registry/`、`backend/app/runtime/context_manager/`、`pair_val

## 星数曲线

```mermaid
xychart-beta
    title "surferttt/RepoForge 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `aa844d198bdb` · [字段定义](../../DATASET.md)*
