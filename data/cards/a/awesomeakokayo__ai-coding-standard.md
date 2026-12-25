# awesomeakokayo/ai-coding-standard

⭐ 3 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/awesomeakokayo/ai-coding-standard) · 个人维护

**给 AI 编码助手喂的工程规范文档集，纠正常见编码失误**

一组以 Markdown 文件组织的工程规范与提示词，用户将其粘贴到聊天 AI 或复制到代码仓库中，供 Claude Code、Cursor、Codex 等编码代理读取，使 AI 生成代码时遵循最小改动、复用优先、处理错误路径、安全默认、验证结果等规则。每个语言目录带独立 README 说明对应框架加载哪个文件，附带 RESEARCH.md 引用 52 个来源支撑规则，并提供清理既有 AI 代码的专用提示词。MIT 许可。README 强调规范需配合格式化、CI、分支保护等工具强制执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 精简常驻规则 + 分语言/框架详细指南的分层结构
- 适配多种工具的规则文件命名约定（CLAUDE.md/.cursor/rules/.clinerules 等）
- RESEARCH.md 附 52 个来源（含反证）支撑每条规则
- 提供 git submodule 方式保持规范更新

## 适用场景

- 为团队仓库配置 AI 编码代理的行为规范
- 让聊天 AI 在写代码前遵循固定工程原则
- 清理已有的 AI 生成代码库，先审计再小步重构

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Engineering guidelines you feed to your AI coding assistant so it writes code like a senior engineer, not like a f
> L29: ├── AGENTS.md                ← compact, always-on rules (drop into any project)
> L33: Each language folder has its own `README.md` saying which file to load for which framework.

## 星数曲线

```mermaid
xychart-beta
    title "awesomeakokayo/ai-coding-standard 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `81b64d16f88e` · [字段定义](../../DATASET.md)*
