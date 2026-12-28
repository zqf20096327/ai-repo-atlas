# waynesutton/builder-skills

⭐ 411 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/waynesutton/builder-skills) · [官网](https://www.npmjs.com/package/@waynesutton/builder-skills) · 个人维护

**为用 Convex 开发应用的开发者提供编码 agent 工作流与安全技能包**

面向使用编码 agent（Claude Code、Codex、Cursor、OpenCode 等）构建 Convex 应用的开发者，提供 14 个 SKILL.md 格式技能，覆盖工作流规划（PRD、任务清单、changelog 同步）、git 安全防护、发布前安全检查（含密钥扫描与鉴权审计）、写作与 PR 证据截图等环节。通过 npx CLI 安装到各 agent 的技能目录，也可作为 Claude Code 插件安装；Convex API 知识已移交官方技能，本仓库不覆盖。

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

- 14 个 SKILL.md 技能：工作流、编码、安全、写作、分享五类
- sec-check 自带密钥扫描脚本，覆盖泄漏密钥、无鉴权函数、prompt injection 等规则
- wrap 读取本地 agent 会话日志生成 PNG/Markdown/HTML 统计卡片
- CLI 自动发现项目内已有的 agent 目录，支持 --target 与 --link

## 适用场景

- 用编码 agent 开发 Convex 应用时规范规划、任务与文档流程
- 部署或开源仓库前让 agent 执行安全检查
- 生成每日/每周 AI 编程会话的统计卡片
- 为 issue/PR 生成前后对比截图证据

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L6: Workflow, coding, security, and writing skills for builders shipping Convex apps. By Wayne Sutton.
> L8: Fourteen skills that teach a coding agent how to run a project: plan before code, keep `task.md`, `changelog.md`, an

## 星数曲线

```mermaid
xychart-beta
    title "waynesutton/builder-skills 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-28"]
    y-axis "stars" 405 --> 412
    line [406, 407, 408, 409, 410, 411, 411]
```

2026-11-29 406 → 2026-12-28 411（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `096f2ebd9696` · [字段定义](../../DATASET.md)*
