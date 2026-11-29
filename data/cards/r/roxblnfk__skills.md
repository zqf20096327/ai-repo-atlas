# roxblnfk/skills

⭐ 65 · PHP · BSD-3-Clause · 推送 2026-11-27 · [GitHub](https://github.com/roxblnfk/skills) · 个人维护

**Composer 插件：把 AI Skills 作为 PHP 依赖分发并同步**

一个 Composer 插件，从 vendor 包与任意 Git 仓库（GitHub/GitLab）下载 AI Skill（含 SKILL.md 的目录），自动发现并同步到项目本地目录（默认 .agents/skills/），供编码 agent 工具读取。提供 skills:init/update/show/add/validate/lint 命令，支持信任模式、别名目录、CI 环境跳过同步、内部技能标记与技能安全预筛脚本；另提供免 PHP 的独立二进制，面向 PHP 团队开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 SKILL.md 自动发现技能，包无需显式声明即可成为供体
- composer install/update 后自动同步技能，CI 环境自动跳过
- skills:validate 供 CI 校验配置与供体冲突，skills:lint 按规范检查技能目录
- 发布免安装 PHP 的独立可执行文件（linux/darwin/windows）

## 适用场景

- PHP 团队通过 Composer 依赖统一分发项目级 AI 编码规范
- 把 GitHub/GitLab 上的技能仓库接入本地 agent 工作目录
- CI 中校验技能配置与第三方技能的安全性

## 场景标签

 · 领域:开发工具/AI 工具链

## 证据(README 行号)

> L11: A **Composer plugin** that downloads AI Skills from your Composer/vendor packages **and** from
> L16: examples, fixtures). The directory name is the skill's identity; coding-agent tools read
> L82: composer skills:validate                                            # config, shipped skills, donor conflicts

## 星数曲线

```mermaid
xychart-beta
    title "roxblnfk/skills 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 48 --> 66
    line [51, 52, 53, 54, 49, 55, 57, 58, 59, 60, 65, 65]
```

2026-10-27 51 → 2026-11-29 65（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `91bf1a9a7aa0` · [字段定义](../../DATASET.md)*
