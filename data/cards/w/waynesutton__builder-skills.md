# waynesutton/builder-skills

⭐ 411 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/waynesutton/builder-skills) · [官网](https://www.npmjs.com/package/@waynesutton/builder-skills) · 个人维护

**为使用 Convex 开发的构建者提供编码 agent 工作流/安全/写作技能包**

一个通过 npx 安装的技能包，包含 14 个 SKILL.md 格式技能，教编码 agent 如何管理项目：任务清单、changelog 与 git 同步、阻止破坏性 git 命令、部署前安全检查（sec-check 内置密钥扫描与脚本审计）、以个人文风写作、生成 PR 截图证据与 AI 编码会话统计卡片。安装器自动探测项目中的 agent 目录，支持安装到 claude/codex/cursor/opencode 等目标。3.0 版起 Convex API 知识移交官方 Convex skills，本包覆盖非 Convex API 的交付环节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个技能覆盖工作流、编码、安全、写作、分享五类
- sec-check 内置密钥扫描脚本，审计仓库内 agent 技能的风险行为
- wrap 读取本地 agent 日志生成会话统计卡片，仅本地读取无网络调用
- CLI 自动探测项目已有 agent 文件夹，支持 --target 与 --link

## 适用场景

- 用 Claude Code/Codex 等开发 Convex 应用时规范工作流与文档
- 部署或开源仓库前做安全检查
- 生成 AI 编码会话的统计卡片
- 为 issue/PR 生成前后对比截图证据

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Fourteen skills that teach a coding agent how to run a project: plan before code, keep `task.md`, `changelog.md`, an
> L90: Convex knowledge (functions, schema, auth, crons, migrations, components) now comes from the official Convex skills

## 星数曲线

```mermaid
xychart-beta
    title "waynesutton/builder-skills 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-22", "2027-01-02"]
    y-axis "stars" 406 --> 412
    line [407, 408, 409, 410, 411, 411]
```

2026-12-04 407 → 2027-01-02 411（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79fdac1d82c6` · [字段定义](../../DATASET.md)*
