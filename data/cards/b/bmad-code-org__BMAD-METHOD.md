# bmad-code-org/BMAD-METHOD

⭐ 57,204 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/bmad-code-org/BMAD-METHOD) · 组织维护

**敏捷 AI 驱动开发方法框架：把想法转化为可交付软件**

BMad Method 是一套 AI 驱动开发（AiDD）方法与技能模块集合，以 Agent Skills 格式分发：BMad Agent（bmad）作为入口负责安装、更新与协调，Fast Lane 处理小改动，Full Depth 流程经规格、UX、架构拆解为工单后构建。通过 npx 安装器或各编码工具的原生插件市场部署到 Claude Code、Codex、Cursor 等工具，需 Node.js 22+/npm、uv 与 Git；核心工具必装，Toolsmith、Founder、Creative、TEA、Loop、Game Dev Studio 为可选模块，可在 _bmad/custom/ 中按项目定制且升级时保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 单一入口 BMad Agent 协调模块安装、更新与流程选择
- 基于开放 Agent Skills 格式，可与第三方技能并用
- 提供 npx 安装器与 Claude Code/Codex/Copilot/Qwen Code/Cursor/Antigravity 原生插件安装
- v6→v7 升级时自动检测旧文件并经确认后迁移

## 适用场景

- 把变更请求走完规划到构建的敏捷交付流程
- 在已有代码库中引入规格化与工单拆解
- 按团队需求定制 agent 行为、规则与模板
- 用可选模块扩展到创业辅导或游戏设计等场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Agile Ai Driven Development — turn an idea or change request into working software without giving up the thinking.
> L34: You need an AI coding tool that supports skills (such as Claude Code, Codex, or Cursor), uv for BMad setup and Pyth
> L53: **Core Tools** holds the `bmad` agent for setup and help plus shared tools, so every install needs it. **BMad Metho

## 星数曲线

```mermaid
xychart-beta
    title "bmad-code-org/BMAD-METHOD 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 55470 --> 57361
    line [55627, 55670, 55744, 55794, 55842, 55859, 55890, 55967, 56045, 56120, 56195, 56230, 56275, 56335, 56438, 56506, 56562, 56602, 56646, 56727, 56802, 56947, 56985, 57030, 57078, 57143, 57204]
```

2026-11-24 55,627 → 2026-12-23 57,204（+1,577）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `444540be80d4` · [字段定义](../../DATASET.md)*
