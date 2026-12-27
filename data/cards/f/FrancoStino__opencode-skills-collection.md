# FrancoStino/opencode-skills-collection

⭐ 100 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FrancoStino/opencode-skills-collection) · [官网](https://www.npmjs.com/package/opencode-skills-collection) · 个人维护

**OpenCode 插件：自动下载并同步 2400+ AI 技能**

面向 OpenCode 用户的插件，内置 2400+ 通用技能的预打包快照，并在启动时自动通过 npm/Bun 下载同步更新。采用 SkillPointer 架构：技能存放在按类别组织的隐藏 vault 中，仅注册约 100 个轻量指针技能，模型在推理时通过 `skill` 工具加载指针、再经 `read` 读取具体 SKILL.md，以控制每步广告条目数量。支持基于风险等级的可选过滤、CI 阶段内容安全扫描与配置驱动的技能补丁。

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

- SkillPointer 架构：2400+ 技能仅注册约 100 个指针，按需经 skill/read 加载
- 启动时自动下载并保持技能同步更新（npm 包，经 Bun 加载）
- 可配置的风险等级过滤、CI 内容安全扫描与技能补丁机制

## 适用场景

- 为 OpenCode 一次性引入大量技能而无需逐个注册
- 通过过滤配置屏蔽含敏感或攻击性内容的技能
- 用补丁在不 fork 上游的情况下修改技能指令

## 场景标签

`编码 Agent` `提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L10: > An OpenCode plugin that bundles and auto-syncs a universal collection of AI skills —
> L17: **OpenCode Skills Collection** ships a pre-bundled snapshot of 2400+ universal skills for OpenCode.
> L20: thousands of entries — the plugin uses a **SkillPointer** architecture: skills are stored in a hidden vault organiz

## 星数曲线

```mermaid
xychart-beta
    title "FrancoStino/opencode-skills-collection 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 92 --> 101
    line [93, 94, 95, 96, 97, 99, 100, 100]
```

2026-11-28 93 → 2026-12-27 100（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `74c09afb1f88` · [字段定义](../../DATASET.md)*
