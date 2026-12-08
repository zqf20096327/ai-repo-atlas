# bmad-code-org/BMAD-METHOD

⭐ 56,275 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/bmad-code-org/BMAD-METHOD) · 组织维护

**为 AI 编码工具提供敏捷 AI 驱动开发的技能模块与方法框架**

BMad Method 是一套面向 AI 驱动开发（AiDD）的敏捷方法与 Agent 技能模块集：通过 npx 安装器或各编码工具的原生插件市场，将专家 Agent（产品、架构、UX、开发等）与工作流装进支持 skills 的 AI 编码工具中，把需求、规格、架构与工单作为上下文在工作会话间传递。核心入口是 `bmad` Agent（负责安装、更新与调度），小改动走一步式 `bmad-build`，复杂工作扩展为共享规格与工单。要求宿主工具支持 skills，依赖 uv、Node.js 22+ 与 Git。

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

- `bmad` Agent 作为统一入口负责安装、更新与工作流调度
- 基于开放的 Agent Skills 格式，可与第三方技能并用
- 支持 Claude Code/Codex/Cursor 等工具的原生插件市场安装
- 通过 `_bmad/custom/` 做项目级定制且可跨版本保留

## 适用场景

- 在 AI 编码工具中以结构化流程管理需求到构建的全过程
- 个人开发者在周末原型项目上按需扩展规划深度
- 团队在既有代码库上共享产品决策与架构上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Agile Ai Driven Development — turn an idea or change request into working software without giving up the thinking.
> L34: You need an AI coding tool that supports skills (such as Claude Code, Codex, or Cursor), uv for BMad setup and Pyth
> L43: npx bmad-method install -m method -t claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "bmad-code-org/BMAD-METHOD 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 55012 --> 56389
    line [55126, 55225, 55269, 55305, 55346, 55367, 55398, 55432, 55480, 55519, 55550, 55578, 55601, 55627, 55670, 55744, 55794, 55842, 55859, 55890, 55967, 56045, 56120, 56195, 56230, 56275, 56275]
```

2026-11-08 55,126 → 2026-12-08 56,275（+1,149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8033fdaceca2` · [字段定义](../../DATASET.md)*
