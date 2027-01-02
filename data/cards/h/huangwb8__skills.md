# huangwb8/skills

⭐ 52 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/huangwb8/skills) · 个人维护 · 中文 README

**为 Claude Code/Codex 用户提供可安装的 Agent Skill 集合与开发流水线**

遵循 Agent Skills 开放标准的项目，包含三部分：17 个可直接安装的通用 Skill（覆盖测试、多 Agent 协作、Prompt 优化、科研绘图、Git 操作等）、Skill 开发维护流水线，以及执行内核 bsk（任务阶段管理、自动检查、证据记录、事件账本、执行记录重放）。配套 BSI 提供 Ed25519 签名发行、文件验证、显式信任与依赖锁定。安装到 ~/.codex/skills/ 与 ~/.claude/skills/ 后在新会话中使用；Kernel 与完整安装器要求 Python 3.11+，远程 bootstrap 兼容 3.8+。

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

- 17 个生产 Skill 覆盖初始化、测试、Prompt 优化、科研绘图、Git 操作与治理
- bensz-skill-kernel 提供任务阶段管理、检查执行、证据保存与记录重放
- BSI 支持 Ed25519 签名发行、文件验证、显式信任与严格安装
- 远程引导安装只需 Python 标准库，最低 Python 3.8

## 适用场景

- 为 Codex 或 Claude Code 安装现成的文本润色、科研绘图等 Skill
- 系统化管理团队中 Skill 的开发、测试、发布与迭代
- 需要可追溯、可重放的 Agent 任务执行与审计记录时使用 bsk

## 场景标签

`多智能体` `编码 Agent` `科研工具` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: Bensz Agent Skills 项目把 Skill 的创建、测试、文档、安装与发布连成可复用的工程流程；更进一步，执行内核`bensz-skill-kernel`（简称BSK）尝试回答：当 Skill 成为 Agent 系统
> L23: - **Skills 开发与维护流水线**：用统一约定串起开发 → 测试 → 文档化 → 安装 → 使用 → 反馈 → 迭代。
> L55: 安装器默认把 Skill 复制到 `~/.codex/skills/` 和 `~/.claude/skills/`；只安装某个 Skill 可追加 `--skill git-commit`。`skills/beta/` 仅在显式传

## 星数曲线

```mermaid
xychart-beta
    title "huangwb8/skills 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-12-04 51 → 2027-01-02 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d2fe0951076` · [字段定义](../../DATASET.md)*
