# waynesutton/builder-skills

⭐ 410 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/waynesutton/builder-skills) · [官网](https://www.npmjs.com/package/@waynesutton/builder-skills) · 个人维护

**为用 Convex 开发应用的构建者提供编码 agent 工作流技能包**

面向使用 Convex 交付应用的开发者，提供 13 个以 SKILL.md 组织的技能，教编码 agent 做代码前分诊、写 PRD、维护 task/changelog/files 三份文档、git 安全操作、上线前安全检查、写作与周报卡片等。通过 npx 安装器写入项目中的 agent 文件夹，支持 Claude Code、Codex、Cursor、OpenCode 等 agent，Convex API 知识本身由官方技能提供。部分技能（sec-check、pr-evidence）附带可在 bash 下运行的脚本。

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

- 13 个技能覆盖工作流、编码、安全、写作、分享五类
- sec-check 附带密钥扫描器与逐函数台账，要求 agent 证明攻击路径
- wrap 读取本地 agent 日志生成 PNG/Markdown/HTML 卡片，仅本地读取
- 安装器自动发现项目中的 agent 文件夹并按 --target 写入

## 适用场景

- 让 Claude Code/Codex 按统一工作流开发 Convex 项目
- 上线前用 agent 做安全检查与密钥泄露扫描
- 为 issue/PR 生成前后对比截图证据
- 生成 AI 编码会话的周报/年度卡片

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7: Workflow, building, and writing skills for builders shipping Convex apps. By Wayne Sutton.
> L9: Thirteen skills that teach a coding agent how to run a project: triage before code, write a PRD, keep `task.md`, `ch
> L17: Convex knowledge (functions, schema, auth, crons, migrations, components) now comes from the official Convex skills

## 星数曲线

```mermaid
xychart-beta
    title "waynesutton/builder-skills 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 403 --> 411
    line [404, 405, 406, 407, 408, 409, 410, 410]
```

2026-11-20 404 → 2026-12-19 410（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `24e8315eb573` · [字段定义](../../DATASET.md)*
