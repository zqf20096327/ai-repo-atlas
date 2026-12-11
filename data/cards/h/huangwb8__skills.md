# huangwb8/skills

⭐ 52 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/huangwb8/skills) · 个人维护 · 中文 README

**为 Claude Code/Codex 提供 Skill 集合与开发流水线**

遵循 Agent Skills 开放标准的可复用 Skill 集合与工程化流水线：`skills/alpha` 提供 17 个生产 Skill（自动测试、多 Agent 协作、Prompt 优化、科研绘图、Git 操作等），并配套安装器、执行内核 `bensz-skill-kernel`（任务阶段管理、检查、证据记录、事件账本、执行重放）与签名发行身份库 `bensz-skill-identity`（Ed25519 签名、信任策略、严格安装）。安装后 Skill 复制到 `~/.codex/skills/` 与 `~/.claude/skills/`，Kernel 要求 Python 3.11+，依赖仅 PyYAML。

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

- 17 个生产 Skill 覆盖测试、协作、Prompt、绘图与 Git 流程
- bensz-skill-kernel 提供任务阶段管理、检查、证据与执行重放
- bensz-skill-identity 支持 Ed25519 签名发行与严格安装
- 安装器支持远程引导安装与静默增量更新

## 适用场景

- 给 Codex/Claude Code 会话批量安装可复用 Skill
- 追踪 Agent 任务执行中哪一步出错、是否遗漏步骤
- 为 Skill 建立签名发行与文件级验证的信任机制

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bensz Agent Skills 项目把 Skill 的创建、测试、文档、安装与发布连成可复用的工程流程；更进一步，执行内核`bensz-skill-kernel`（简称BSK）尝试回答：当 Skill 成为 Agent 系统
> L55: 安装器默认把 Skill 复制到 `~/.codex/skills/` 和 `~/.claude/skills/`；只安装某个 Skill 可追加 `--skill git-commit`。`skills/beta/` 仅在显式传
> L241: - Agent Skills 文件格式遵循开放标准；实际触发能力取决于宿主对 Skill 目录的支持。

## 星数曲线

```mermaid
xychart-beta
    title "huangwb8/skills 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-30", "2026-12-10", "2026-12-11"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-11-12 50 → 2026-12-11 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `65b81a64b4a9` · [字段定义](../../DATASET.md)*
