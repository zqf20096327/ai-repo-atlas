# olehsvyrydov/AI-development-team

⭐ 21 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/olehsvyrydov/AI-development-team) · 个人维护

**装进编辑器的 AI 开发团队：43 个 agent 技能与带审批门禁的流程框架**

以 Claude Code 插件或通用安装脚本分发的 agent 团队框架：15 个核心角色（产品、架构、前后端、评审、QA、安全等）加按需专家与自动加载语言技能，配 workflow-engine 按变更规模（solo/small-team/regulated 预设）决定所需门禁。Claude Code 插件形态下，硬性门禁未满足时机械拦截 git commit/push 与 gh pr create；其余编辑器中门禁仅为指令约束。默认零付费账号，用文件工单与 markdown 知识库，Jira/Confluence、MCP memory 为可选叠加。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个 agent 技能 + workflow-engine + 按变更规模调整的流程定义
- Claude Code 插件形态下拦截 commit/push/PR 直至硬门禁满足
- 通用 install.sh 同时接入 Claude Code、Cursor、Kiro、VS Code 四种编辑器
- 默认零付费依赖：文件工单 + markdown 知识库，工具为可选叠加

## 适用场景

- 在编辑器里用角色化 agent 团队跑需求→架构→开发→评审→QA 流程
- 用按工单记录的审批门禁约束 agent 不能跳过设计/安全评审
- 同一套技能跨多个项目、多个编辑器复用

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > **A reusable AI agent-team framework for your editor.** 43 agent skills (a 15-agent core team + optional specialis
> L14: - **The `workflow-engine`** — a skill that classifies each change, records the gates it requires per ticket, and te
> L77: **Any editor — the installer.** Still supported, and the only path for Cursor, Kiro and VS Code.

## 星数曲线

```mermaid
xychart-beta
    title "olehsvyrydov/AI-development-team 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 17 --> 22
    line [18, 20, 21, 21]
```

2026-11-26 18 → 2026-12-25 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2ccad9703eee` · [字段定义](../../DATASET.md)*
