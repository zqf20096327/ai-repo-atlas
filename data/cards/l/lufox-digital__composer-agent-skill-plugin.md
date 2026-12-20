# lufox-digital/composer-agent-skill-plugin

⭐ 12 · PHP · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lufox-digital/composer-agent-skill-plugin) · 组织维护

**为 PHP 项目通过 Composer 分发管理 AI Agent 技能的插件**

一个 Composer 插件，把 AI agent 技能作为项目依赖来管理：支持三种引入方式——专用 type 包、任意包内 extra.ai-agent-skill 字段、以及经 composer.skills.lock 锁定的 GitHub/本地路径直连源。插件在安装/更新时自动发现技能，经仿 allow-plugins 的信任确认后生成兼容 openskills 的 XML 索引写入 AGENTS.md，供 agent 读取；提供 list-skills/read-skill/skills:add/skills:trust/skills:outdated 等 CLI 命令，含路径安全校验与 CI 非交互模式下的信任兜底策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种技能引入途径（专用包/extra 字段/GitHub 与本地直连源）统一进入同一发现、信任与 AGENTS.md 管线
- 自动发现已安装技能并生成兼容 openskills 的 XML 索引写入 AGENTS.md
- 仿 Composer allow-plugins 的信任模型，支持 glob、deny/revoke 与 CI 非交互兜底
- GitHub 源支持 Composer 风格 semver 约束与 skills.lock 固定提交

## 适用场景

- 在 PHP 项目里用 composer require 声明并安装 AI agent 技能依赖
- 为团队集中管理技能来源、版本锁定与过期检查
- 防止传递依赖悄悄向项目注入 agent 技能指令

## 场景标签

 · 领域:开发工具/依赖管理

## 证据(README 行号)

> L3: A Composer plugin for **AI agent skills** in PHP projects. Skills are **skill dependencies** of your repo: you decla
> L16: - **AGENTS.md generation**: Creates XML skill index compatible with openskills
> L165: Skills are instructions an AI agent will follow in your project. To prevent transitive dependencies from silently 

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/composer-agent-skill-plugin 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-13", "2026-12-20"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-05 11 → 2026-12-20 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e60cae466787` · [字段定义](../../DATASET.md)*
