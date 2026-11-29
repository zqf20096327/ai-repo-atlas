# FrancoStino/opencode-skills-collection

⭐ 93 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/FrancoStino/opencode-skills-collection) · [官网](https://www.npmjs.com/package/opencode-skills-collection) · 个人维护

**为 OpenCode 用户自动下载并同步 2400+ AI 技能的插件**

OpenCode 插件，捆绑 2400+ 通用技能的预打包快照并在启动时自动同步。采用 SkillPointer 架构：技能存放在按类别组织的隐藏 vault 中，仅注册约 100 个轻量指针技能以控制上下文占用；模型在推理时通过 skill 工具加载指针，再用 read 读取所选 SKILL.md。支持按风险等级过滤技能（默认全量加载、过滤需配置）、CI 阶段的内容安全扫描与配置驱动的技能内容补丁。依赖 Bun ≥ 1.3，通过 OpenCode 配置文件安装。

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

- SkillPointer 架构：约 100 个指针技能替代 2450 条注册项，控制上下文占用
- 按风险等级（safe/critical/offensive 等）的可配置技能过滤
- CI 阶段检测并剥离递归调用等危险技能模式
- 配置驱动的 Skill Patcher 可中性化问题指令

## 适用场景

- 为 OpenCode 会话提供按需加载的技能库
- 避免数千条技能说明涌入模型上下文
- 屏蔽含攻击性安全工具的技能内容

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: > An OpenCode plugin that bundles and auto-syncs a universal collection of AI skills —
> L17: **OpenCode Skills Collection** ships a pre-bundled snapshot of 2400+ universal skills for OpenCode.
> L20: thousands of entries — the plugin uses a **SkillPointer** architecture: skills are stored in a hidden vault organiz

## 星数曲线

```mermaid
xychart-beta
    title "FrancoStino/opencode-skills-collection 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-29"]
    y-axis "stars" 85 --> 94
    line [86, 89, 90, 87, 90, 92, 93, 93]
```

2026-10-27 86 → 2026-11-29 93（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `07dcc61cd298` · [字段定义](../../DATASET.md)*
