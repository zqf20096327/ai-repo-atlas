# bmad-code-org/BMAD-METHOD

⭐ 57,299 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/bmad-code-org/BMAD-METHOD) · 组织维护

**面向开发者的敏捷 AI 驱动开发方法与 agent 技能模块生态**

BMad Method 是一套以 Agent Skills 格式组织的敏捷 AI 驱动开发（AiDD）方法，通过 `bmad` 主 agent 协调多个专职 agent（产品、UX、架构、开发等），把想法或变更请求推进为可运行的软件，并将决策与上下文持久化为项目内规格与工单。安装基于 npx 安装器或 skills CLI，也可通过 Claude Code、Codex、Copilot、Qwen Code 等工具的原生插件市场安装。运行依赖支持 skills 的 AI 编码工具、uv、Node.js 22+、npm 与 Git。提供 Toolsmith、Founder、Creative、TEA、Loop 等可选模块，支持在 `_bmad/custom/` 自定义而不需 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 35,154 位贡献者
- 涨星:近 1 天 **+56**(自 20261016 起算)
- 安装:npm 包 `bmad-method` 月下载 76,157

## 能力要点

- `bmad` 主 agent 负责安装、更新、状态检查与工作流调度
- 基于开放 Agent Skills 格式，可与其他第三方技能并用并经 Toolsmith 优化评估
- 提供 6 类官方可选模块（Toolsmith/Founder/Creative/TEA/Loop/GDS）
- v7 安装器自动检测 v6 遗留文件并执行迁移计划确认

## 适用场景

- 在现有代码库中引入结构化的 AI 驱动开发流程
- 为团队沉淀共享的产品规格、架构与工单上下文
- 按项目需要扩展游戏开发、测试策略等专项模块

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Agile Ai Driven Development — turn an idea or change request into working software without giving up the thinking.
> L34: You need an AI coding tool that supports skills (such as Claude Code, Codex, or Cursor), uv for BMad setup and Pyth
> L43: npx bmad-method install -m method -t claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "bmad-code-org/BMAD-METHOD 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 55589 --> 57454
    line [55744, 55794, 55842, 55859, 55890, 55967, 56045, 56120, 56195, 56230, 56275, 56335, 56438, 56506, 56562, 56602, 56646, 56727, 56802, 56947, 56985, 57030, 57078, 57143, 57204, 57257, 57299]
```

2026-11-26 55,744 → 2026-12-25 57,299（+1,555）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e909f4190926` · [字段定义](../../DATASET.md)*
