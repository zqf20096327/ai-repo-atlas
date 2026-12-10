# cocofhu/grasp

⭐ 357 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/cocofhu/grasp) · 个人维护 · 中文 README

**自托管工作区：可视化编排多个编码 agent 并管理并行开发**

自托管工作区，用于以编码 agent 交付软件：输入一句话任务后可运行为 workflow（FSM 画布上的多步流水线，含澄清、实现、测试与人工门禁）或 Solo 会话（单 agent 独占沙箱）。实际编码由 Cursor、Claude Code、Codex、CodeBuddy、Trae、OpenCode、DeepSeek Harness、Kimi Code 等 CLI 完成，Grasp 提供画布、Docker/Kubernetes/E2B 沙箱、人工审批与历史记录，以 Docker Compose 在自有基础设施上运行，MIT 许可。架构为 Vue 3 前端 + Go 服务器（FSM 引擎、SQLite、Artifact MCP）+ 沙箱网关。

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

- FSM 画布编排多步工作流：agent/分支/人工门禁节点与 success/failure/rollback 边
- 支持 8 种编码 agent CLI，沙箱支持 Docker/Kubernetes/E2B
- 澄清卡、结构化 artifact（spec/计划/测试结果/HTML 预览）与版本化历史
- 按 workflow/来源/模型的 token 与成本追踪

## 适用场景

- 多项目并行时统一查看各编码 agent 的运行状态与产出
- 为可重复交付定义带测试与人工签核的可视化流程
- 审查 agent 输出时通过 artifact 与 diff 门禁批准或打回

## 场景标签

`工作流自动化` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: **Grasp** is a self-hosted workspace for shipping software with coding agents. Describe a task in one sentence and 
> L37: Coding-agent CLIs do the work: **Cursor, Claude Code, Codex, CodeBuddy, Trae, OpenCode, DeepSeek Harness and Kimi C

## 星数曲线

```mermaid
xychart-beta
    title "cocofhu/grasp 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 352 --> 370
    line [367, 368, 369, 368, 369, 366, 368, 353, 354, 356, 357, 357]
```

2026-11-11 367 → 2026-12-10 357（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1411424dde0c` · [字段定义](../../DATASET.md)*
