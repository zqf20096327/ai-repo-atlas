# jpoindexter/ux-flow-skills

⭐ 11 · HTML · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jpoindexter/ux-flow-skills) · 个人维护

**为编码 agent 提供 15 个 UX 流程与布局模式的技能包**

将 Stripe、Linear、GOV.UK 等产品中验证过的 UX 流程与布局模式整理为 15 个 SKILL.md 格式的 agent 技能，覆盖注册登录、引导、结账、表单、错误处理、AI 对话界面等场景。通过触发条件描述或 /userflow 调度器自动加载，并生成 flow-report.html 流程报告。以纯 markdown 分发，无运行时与依赖，安装方式为 npx skills CLI 或符号链接到各 agent 的 skills 目录。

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

- 15 个 SKILL.md 格式技能，覆盖 onboarding/auth/checkout/tables 等核心流程
- /userflow 调度器按任务选择技能并生成 flow-report.html 报告
- 每个技能含反模式清单，曾由独立 agent 做行为测试与事实核查
- 纯 markdown 无依赖，任何可读文件的 agent 均可使用

## 适用场景

- 让 Claude Code 在生成登录/定价页等界面时套用成熟 UX 模式
- 对现有产品的 signup、结账等流程做反模式审计
- 为编码 agent 建立可复用的交互设计知识库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 15 reference skills that teach coding agents (Claude Code, Codex, Gemini CLI, Copilot, Cursor, DeepSeek, or anything
> L34: Each skill follows the Agent Skills specification: a directory with a `SKILL.md` containing YAML frontmatter (`name
> L45: Because it's plain markdown with standard frontmatter, any agent that can read files can use these — skill-aware ha

## 星数曲线

```mermaid
xychart-beta
    title "jpoindexter/ux-flow-skills 星数(近 3 点)"
    x-axis ["2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-27 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69470438c390` · [字段定义](../../DATASET.md)*
