# Leeli0324/skillbridge

⭐ 71 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Leeli0324/skillbridge) · 个人维护

**把一份 SKILL.md 编译到 45+ 个 AI 编码代理的技能分发 CLI**

零依赖 Python CLI（命令名 skillbridge，PyPI 包名 skillbridge-cli），读取一份规范化的 skills/<name>/SKILL.md（Claude Code 格式超集），解析 frontmatter 后按每个代理的官方文档格式渲染：skill-dir、rules、instructions、无技能机制（Aider conventions/Cline workflows）四类目标，共 45 个。带 loss-aware 字段报告（--report）、.skillbridge/manifest.json 所有权清单拒绝覆盖外来文件、幂等 marker 合并（byte-stable）、CI 可用 --check 漂移检测。限制：sidecar 文件仅复制到 skill-dir 目标；部分目标未经第一方文档验证。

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

- 一份规范 SKILL.md 编译为 45 个代理目标的原生格式（18 skill-dir/13 rules/14 instructions）
- --report 逐目标列出哪些字段保留、哪些被丢弃
- manifest.json 所有权清单与 --force/--dry-run 防误覆盖机制
- 幂等 marker 合并，重跑 sync 零 diff，支持 monorepo/CI 的 --check

## 适用场景

- 同一技能要在 Claude Code、Cursor、Copilot 等多个代理间共享时避免手工维护多份副本
- 团队把技能放在 git 单一来源，用 CI --check 校验各代理文件是否漂移
- 给 Cline/Aider 这类没有 SKILL.md 机制的代理也分发同一份技能

## 场景标签

 · 领域:开发者工具/AI 编码代理生态

## 证据(README 行号)

> L5: A zero-dependency CLI that compiles a single canonical `SKILL.md` into
> L127: Your skills live in `skills/<name>/SKILL.md` — a superset of the Claude
> L180: ## Supported agents (45 targets)

## 星数曲线

```mermaid
xychart-beta
    title "Leeli0324/skillbridge 星数(近 11 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 109
    line [21, 31, 42, 52, 66, 76, 87, 92, 101, 71, 71]
```

2026-12-07 21 → 2026-12-26 71（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e60edbf1a84f` · [字段定义](../../DATASET.md)*
