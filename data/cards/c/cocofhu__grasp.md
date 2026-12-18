# cocofhu/grasp

⭐ 358 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管的编码 agent 工作区：从任务描述到可评审 PR**

为软件交付设计的自托管编码 agent 工作区。提供两种工作模式：多阶段 workflow（Clarify→Implement→Test & review→Deliver，Agent 在同一对话与沙箱工作区接续交接）与一次性任务的 Solo 会话（带 IDE、终端、浏览器的独立沙箱）。核心机制包括一次一问的澄清卡片、结构化版本化工件（spec/plan/测试结果/review/HTML 预览）作为节点完成门槛、画布上可回滚的工作流编排，以及按工作流/模型统计的 token 成本追踪。Agent CLIs 在 Docker/Kubernetes/E2B 沙箱中运行，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布式多阶段 workflow：成功/回滚边、版本历史与发布
- 结构化工件（Artifact MCP）作为节点完成门槛，含 HTML 实时预览与批注
- 八种编码 agent CLI 统一接入，凭证按 run 注入
- token/成本按 workflow、来源与模型追踪

## 适用场景

- 同时推进多个项目时追踪各编码 agent 的运行状态
- 让 agent 交付前先澄清需求并确认范围
- 查看测试结果与代码变更后再合并 agent 开出的 PR
- 快速调试或一次性修改交给 Solo 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: **Grasp** is a self-hosted workspace for software delivery with coding agents. Use a **workflow** for repeatable st
> L33: Coding-agent CLIs do the work. Grasp runs **Cursor, Claude Code, Codex, CodeBuddy, Trae, OpenCode, DeepSeek Harness

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-18"]
    y-axis "stars" 352 --> 370
    line [369, 366, 368, 353, 354, 356, 357, 357]
```

2026-11-19 369 → 2026-12-18 357（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f307e66e12cc` · [字段定义](../../DATASET.md)*
