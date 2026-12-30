# superlucky84/ctxbin

⭐ 14 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/superlucky84/ctxbin) · [官网](https://superlucky84.github.io/ctxbin/) · 个人维护

**CLI 工具：为 AI 编码 agent 存取复用项目上下文与技能**

ctxbin 是一个 Node.js CLI，将分支级上下文、agent 规则与技能以 Markdown/skillpack/skillref 形式存入 Upstash Redis 哈希，供同一仓库分支上的多个 AI agent 交接复用。通过 `ctx save/load`、`agent save/load`、`skill save/load` 等子命令操作，键名可在 git 仓库内按分支自动推断；`sync` 与 `agents install` 可将远程技能与 agent 安装到本地 Claude Code、Codex、Antigravity 的技能目录，支持 dry-run 预览、选择器、prune 与回滚。运行前提是必须创建 Upstash Redis 数据库并配置 REST URL/token。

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

- 基于 git 分支自动推断上下文键，支持 ctx/agent/skill 三类存储
- sync 将远程技能与 agent 安装到 Claude Code/Codex/Antigravity 本地目录
- skillpack（tar.gz+Base64）与 skillref（GitHub 目录引用）两种技能打包方式
- 安装前 dry-run 校验、目标目录锁与失败回滚

## 适用场景

- 多个 AI agent 在同一仓库分支间交接工作上下文
- 把团队沉淀的技能和 agent 规则分发安装到本地 Claude Code/Codex
- 保存和加载可复用的提示词与工作流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Minimal, deterministic CLI to save and load **context**, **agents**, and **skills** in Upstash Redis hashes,
> L5: It is designed for fast handoff between AI agents working on the same repo/branch,
> L14: > ⚠️ **Prerequisite:** ctxbin requires Upstash Redis for storage.

## 星数曲线

```mermaid
xychart-beta
    title "superlucky84/ctxbin 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `69969c0e9755` · [字段定义](../../DATASET.md)*
