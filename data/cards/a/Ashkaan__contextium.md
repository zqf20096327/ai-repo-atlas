# Ashkaan/contextium

⭐ 38 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Ashkaan/contextium) · [官网](https://contextium.ai) · 个人维护

**为 AI 编程工具建立持久上下文工作台的开源框架**

Contextium 用一个 git 仓库承载所有项目的规范、路线图、决策记录与会话日志，配合 AGENTS.md 与 .agents/ 目录让多个 AI 编程工具读取同一份上下文。核心机制包括：思考与执行分离的三动词 Loop、每会话独立 git worktree、spec-kit/MADR 格式的规格与决策文件、推送前的脚本化检查，以及三层记忆。支持 T3 Code、Claude Code、Codex、Gemini CLI 等工具接入；脚本需 Node 22.6+ 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 git 工作台，多工具共享 AGENTS.md 与 .agents/，无需逐工具同步
- 思考/执行间的 fresh-context 边界设计，配 /spec-audit 与 /implement-audit 双审查
- 评审由 Codex 或 Grok CLI 执行且跳过撰写该工作的模型
- 每个会话独立 git worktree，路线图按行合并支持并行会话

## 适用场景

- 让 AI 编程会话长期延续项目上下文与规范
- 多个 AI 工具（Claude Code/Codex/Gemini CLI）共用同一套工作约定
- 以 spec 与决策记录管理 AI 辅助开发的项目流程
- 为 AI 编写的代码强制执行评审与检查流程

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: > Give your AI an operating system.
> L7: agreement in `AGENTS.md` and the rest in `.agents/` — and every supported tool reads that one copy,
> L62: The installer's first question is which tool you drive the workbench with. T3 Code is the recommended

## 星数曲线

```mermaid
xychart-beta
    title "Ashkaan/contextium 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-04 37 → 2027-01-02 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b642cffceea2` · [字段定义](../../DATASET.md)*
