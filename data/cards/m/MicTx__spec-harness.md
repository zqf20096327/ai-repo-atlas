# MicTx/spec-harness

⭐ 320 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/MicTx/spec-harness) · 个人维护 · 中文 README

**给 AI 编程智能体提供任务包工作流与 Git 门禁的 CLI**

两相任务包工作流工具：先冻结目标与验收标准，再按证据执行、恢复和交付，通过 Git 门禁约束长期改动。提供单一 /spec 技能入口（plan/run/repair/check/push/doctor/status/purge/learn 子意图），支持多宿主安装（原生插件包、npx skills、uv tool install）与自动探测宿主 hook，更新 CLI 支持国内镜像。需要 Python 3.9+、Git、Bash。代码采用 PolyForm Noncommercial 1.0.0，商业使用需另行授权。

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

- /spec 单一入口覆盖规划、执行、修复、交付与维护子命令
- 安装器自动探测宿主并只写入自身 hook，支持 DRY_RUN 预览
- update 命令支持 GitHub 与国内镜像双源及发布包校验
- 运行态临时文件写入 .git/info/exclude，不改写提交历史

## 适用场景

- 让 AI 编程智能体按冻结的验收标准执行长期改动
- 对智能体交付做证据与 Git 门禁校验
- 多宿主（Claude Code/Gemini CLI/Codex 等）统一安装与更新任务包工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 AI 编程智能体的两相任务包工作流：先冻结目标和验收，再按证据执行、恢复和交付。
> L25: - **原生插件包**（适合 Claude Code / Gemini CLI / Codex CLI / Pi / Agent Plugins 1.0 / dsh）：从 GitHub Releases 下载对应插件压缩包，或在源

## 星数曲线

```mermaid
xychart-beta
    title "MicTx/spec-harness 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-18"]
    y-axis "stars" 312 --> 321
    line [313, 314, 316, 317, 318, 320, 320]
```

2026-11-19 313 → 2026-12-18 320（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3307b16f2ccf` · [字段定义](../../DATASET.md)*
