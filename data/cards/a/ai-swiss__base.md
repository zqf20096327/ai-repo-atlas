# ai-swiss/base

⭐ 75 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ai-swiss/base) · [官网](https://a-i.swiss/en/base) · 组织维护

**让个人与团队在 Markdown 中自有、验证并传承与 AI 协作的方法知识**

BASE 是一个开放框架与标准提案：用户以自有 UTF-8 Markdown 文件（AGENTS.md/SKILL.md）承载规则、工作方法与知识，配套 npm 分发的 `base` 程序做确定性校验（规则范围、无缺口/无冲突决策表、变更预览 witness、工具授权门控），`base find`/`base at` 按任务精准投递上下文，`base serve` 提供本地浏览器 Studio 或只读 MCP 服务器。需 Node.js 22+，本地运行无遥测无自有网络调用。文档与格式关键词提供英/法/德/意语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性代码校验规则、决策表与声明动作，与语言模型灵活性结合
- 基于标准 AGENTS.md/SKILL.md，兼容 Claude Code、Codex、Gemini CLI、Copilot 等工具
- 两阶段编辑：base change 输出 diff 与 witness，base keep 以 witness 验证后落盘
- 本地运行、无遥测、无自有网络调用；base run 默认阻止未授权工具

## 适用场景

- 把公司商业政策（折扣规则、审批条件）结构化为 AI 可查证的决策表
- 团队将资深员工的工作方法沉淀为可传承、可审计的 Markdown 知识库
- 在多家 AI 编码工具之间复用同一套规则与流程，不被单一供应商锁定

## 场景标签

`知识库管理` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: **BASE** (Build Assistants with a Structure of Expertise) is a free framework and open standard proposal from Switz
> L49: - **Combine language-model flexibility with deterministic verification.** Language models excel at open-ended dialo
> L52: - **Unify your AI tools while staying independent, even from BASE.** BASE builds directly on standard `AGENTS.md` a

## 星数曲线

```mermaid
xychart-beta
    title "ai-swiss/base 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 65 --> 76
    line [66, 67, 68, 72, 73, 74, 75, 75]
```

2026-12-03 66 → 2027-01-01 75（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f4f777b695cc` · [字段定义](../../DATASET.md)*
