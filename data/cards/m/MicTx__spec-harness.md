# MicTx/spec-harness

⭐ 320 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/MicTx/spec-harness) · 个人维护 · 中文 README

**为 AI 编程智能体提供任务包工作流与 Git 门禁管理**

以 Skill/插件形式安装到多种智能体宿主的 CLI 工作流工具：用 /spec 单一入口把长期改动拆为两相任务包——先冻结目标与验收，再按证据执行、恢复、交付；子命令覆盖规划、续跑、修复、复验、Git 推送、诊断与状态报告。安装器支持多宿主自动探测与国内镜像更新。需要 Python 3.9+、Git、Bash。代码采用 PolyForm Noncommercial 1.0.0，商业使用需另行书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /spec 单一技能入口：plan/run/repair/check/push/doctor/status 子意图
- 任务包冻结目标与验收，凭证据与 Git 门禁交付
- 支持 Claude Code、Gemini CLI、Codex CLI 等多宿主插件包安装
- update 命令支持 GitHub 失败时回落国内镜像

## 适用场景

- 让编程智能体按可验证范围执行长周期改动
- 任务中断后按证据恢复并复验交付
- 需要商业授权约束的开源工作流工具选型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 AI 编程智能体的两相任务包工作流：先冻结目标和验收，再按证据执行、恢复和交付。
> L25: - **原生插件包**（适合 Claude Code / Gemini CLI / Codex CLI / Pi / Agent Plugins 1.0 / dsh）：从 GitHub Releases 下载对应插件压缩包，或在源
> L109: 软件代码采用 PolyForm Noncommercial 1.0.0；商业使用需另行书面授权。

## 星数曲线

```mermaid
xychart-beta
    title "MicTx/spec-harness 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-13"]
    y-axis "stars" 306 --> 321
    line [307, 310, 311, 312, 313, 314, 316, 317, 318, 320, 320]
```

2026-11-14 307 → 2026-12-13 320（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `5fce2ffd13db` · [字段定义](../../DATASET.md)*
