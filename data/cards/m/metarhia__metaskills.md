# metarhia/metaskills

⭐ 61 · JavaScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/metarhia/metaskills) · [官网](https://metarhia.com) · 组织维护

**为 AI 编码助手与 IDE 提供的 Metarhia 技术栈技能包**

以 npm 包形式发布的 agent skills 集合，内容为可复用的指令文档（SKILL.md），覆盖 Metarhia 技术栈的代码风格、命名约定、数据结构、GoF 模式、错误处理与 npm 发布流程等。安装后通过 npx metaskills 自动检测本机 IDE 并以符号链接方式接入 Cursor、Claude Code、Windsurf、VS Code、Gemini、Antigravity 等的技能目录；已存在的用户自有技能目录会被跳过并报告。附带 lint、技能校验与基于 Claude Code CLI 的 agent 评测脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx metaskills 自动检测 IDE 并符号链接技能目录，不复制文件
- 支持 Cursor/Claude/Windsurf/VS Code/Gemini/Antigravity 六类目标目录
- 技能含 js-conventions、error-handling、npm-publish 等 SKILL.md 文档
- 提供 evals 脚本：用 Claude Code CLI 运行 agent 评测用例

## 适用场景

- 让团队 IDE 中的 AI 助手遵循 Metarhia 代码风格与架构约定
- 在多个 AI 编码工具间共享同一套项目技能文档
- 开发新技能后用 evals 用例验证 agent 是否正确调用

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: Agent skills for the Metarhia tech stack: reusable instructions for AI assistants and IDEs (Cursor, VS Code, Claude 
> L45: Skills live under `skills/<name>/SKILL.md`:

## 星数曲线

```mermaid
xychart-beta
    title "metarhia/metaskills 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 59, 60, 61]
```

2026-10-28 59 → 2026-11-30 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e7105c149504` · [字段定义](../../DATASET.md)*
