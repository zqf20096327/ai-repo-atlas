# waynesutton/builder-skills

⭐ 411 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/waynesutton/builder-skills) · [官网](https://www.npmjs.com/package/@waynesutton/builder-skills) · 个人维护

**为用 Convex 交付应用的开发者提供编码 agent 的技能包**

面向使用 Convex 开发应用的开发者，提供 14 个供编码 agent 读取的技能（SKILL.md 格式）：工作流管理（PRD、task.md/changelog.md/files.md 文档同步）、git 安全防护、发布前安全检查（sec-check 密钥扫描与攻击路径验证）、设备应用安全审查（lapis-sec-check）、写作辅助与 PR 证据图生成（pr-evidence）、AI 编码会话统计卡片（wrap）。通过 npx CLI 安装到 Claude Code、Codex、Cursor、OpenCode 等目标目录。Convex API 相关技能已迁至官方，3.0 起仅保留周边交付技能。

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

- 14 个 SKILL.md 技能，覆盖工作流、编码、安全与写作四类
- sec-check 密钥扫描器与攻击路径验证，覆盖泄露密钥、无鉴权函数、prompt 注入等规则
- pr-evidence 从本地页面截图拼接成标注对比图，默认不上传不发布
- wrap 读取本地 agent 日志生成 PNG/Markdown/HTML 会话统计卡片

## 适用场景

- 用 Claude Code/Codex 等 agent 开发 Convex 应用时规范工作流与文档
- 部署前或仓库公开前做安全检查
- 为 issue/PR 生成修改前后对比图
- 生成个人 AI 编码会话的统计卡片

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: Workflow, coding, security, and writing skills for builders shipping Convex apps. By Wayne Sutton.
> L9: Fourteen skills that teach a coding agent how to run a project: plan before code, keep `task.md`, `changelog.md`, an
> L80: `--target` takes `claude` (`.claude/skills`), `codex` (`.codex/skills`), `cursor` (`.cursor/skills`), `opencode` (`

## 星数曲线

```mermaid
xychart-beta
    title "waynesutton/builder-skills 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 404 --> 412
    line [405, 406, 407, 408, 409, 410, 411, 411]
```

2026-11-24 405 → 2026-12-23 411（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `62f0d62b7aef` · [字段定义](../../DATASET.md)*
