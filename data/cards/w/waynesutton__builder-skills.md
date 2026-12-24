# waynesutton/builder-skills

⭐ 411 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/waynesutton/builder-skills) · [官网](https://www.npmjs.com/package/@waynesutton/builder-skills) · 个人维护

**为使用 Convex 开发的编程 agent 提供工作流/安全/写作技能包**

面向 shipping Convex 应用的开发者的 14 个 agent 技能集合：工作流类（PRD、task.md/changelog.md/files.md 文档同步、git 安全防护）、编码类（根因分析、代码风格）、安全类（sec-check 密钥扫描与攻击路径验证、lapis 设备安全审查）、写作与分享类（文章起草、PR 证据截图、编码会话年度卡片）。通过 npx CLI 安装到 Claude Code/Codex/Cursor/OpenCode 等 agent 目录，3.0 起将 Convex API 技能移交官方仓库，只保留非 Convex API 部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 SKILL.md 技能，覆盖工作流、编码、安全、写作四类
- npx CLI 自动探测项目中的 agent 目录并安装技能，支持 --target/--link
- sec-check 自带密钥扫描脚本并审查仓库内其他 agent 技能
- wrap 读取本地 Claude Code/Codex 等 agent 日志生成 PNG/Markdown/HTML 统计卡片

## 适用场景

- 让编程 agent 按固定流程管理任务、文档与 git 操作
- 部署或开源前对仓库做安全检查
- 为 issue/PR 生成前后对比截图证据
- 统计一周或一年内的 AI 编码会话

## 场景标签

`工作流自动化` `编码 Agent` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L6: Workflow, coding, security, and writing skills for builders shipping Convex apps. By Wayne Sutton.
> L8: Fourteen skills that teach a coding agent how to run a project: plan before code, keep `task.md`, `changelog.md`, an
> L79: `--target` takes `claude` (`.claude/skills`), `codex` (`.codex/skills`), `cursor` (`.cursor/skills`), `opencode` (`

## 星数曲线

```mermaid
xychart-beta
    title "waynesutton/builder-skills 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 404 --> 412
    line [405, 406, 407, 408, 409, 410, 411, 411]
```

2026-11-25 405 → 2026-12-24 411（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c1a483f85b2a` · [字段定义](../../DATASET.md)*
