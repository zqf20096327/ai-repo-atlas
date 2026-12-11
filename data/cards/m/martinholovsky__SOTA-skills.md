# martinholovsky/SOTA-skills

⭐ 33 · Python · CC-BY-4.0 · 推送 2026-12-09 · [GitHub](https://github.com/martinholovsky/SOTA-skills) · [官网](https://probably.group) · 个人维护

**为 AI 编码助手提供 43 项工程实践技能库**

面向 Claude Code 等编码 agent 的技能指令库：43 个技能（350 文件）覆盖安全编码、云、合规、UX 写作等，按 BUILD/AUDIT 两种模式路由，仅在任务命中时加载对应规则文件，并在每轮重新陈述规则以在长上下文中保持生效。安装方式为 Claude Code 插件市场或 git clone 后运行 install.sh 软链到 .claude/skills。带 7 个 slash 命令（初始化、审计、深度审计、无人值守等）。作者给出 59%→98% 的覆盖度测量；非 Claude Code 的 agent 不支持逐轮重述机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个技能按任务路由加载，规则每轮重述（Claude Code hook 实现）
- BUILD + AUDIT 双模式与 7 个 slash 命令
- 内置 OWASP、SLSA、GDPR、NIST 等标准条目引用
- 提供 git clone + install.sh 的源码安装方式

## 适用场景

- 让 Claude Code 按安全与合规标准生成代码
- 对不熟悉的代码库做结构化审计
- 长期 agent 会话中保持工程规范不遗忘

## 场景标签

`提示工程` `代码审查` `编码 Agent` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9:  SOTA Engineering Skills — 40+ Claude Code skills to build and audit software at state-of-the-art practices
> L31: Under the hood: **43 skills (350 files, ~95k lines)** of state-of-the-art 2026
> L47: Skills are discovered from `.claude/skills/` (per project) or `~/.claude/skills/`

## 星数曲线

```mermaid
xychart-beta
    title "martinholovsky/SOTA-skills 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-12 28 → 2026-12-11 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ca6c216c51c7` · [字段定义](../../DATASET.md)*
