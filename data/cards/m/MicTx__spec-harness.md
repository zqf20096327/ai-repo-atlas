# MicTx/spec-harness

⭐ 320 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MicTx/spec-harness) · 个人维护 · 中文 README

**给 AI 编程智能体的两相任务包工作流工具**

以 Skill 形式安装到 Claude Code、Gemini CLI、Codex 等多种智能体宿主的任务包工作流工具：先用 /spec 冻结目标与验收标准，再按证据执行、恢复和交付，通过 Git 门禁（worktree、验证命令、授权推送）约束智能体的改动范围。支持规划、运行、修复、检查、推送、状态诊断等子命令，可从任务包与 Git 记录归集业务级 skill，提供国内镜像更新通道。非商业许可，商业使用需另行授权。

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

- /spec 单一入口的规划-执行-交付工作流，冻结目标与验收
- Git 门禁机制：worktree 隔离、证据记录、授权后推送合入
- 多宿主适配：Claude Code/Gemini/Codex/Cursor 等安装方式
- spec-harness update CLI，支持国内镜像与版本校验

## 适用场景

- 让 AI 编程智能体按验收标准完成并验证代码改动
- 长期开发中管理智能体的任务范围与交付门禁
- 从历史任务包沉淀团队业务级 skill

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 AI 编程智能体的两相任务包工作流：先冻结目标和验收，再按证据执行、恢复和交付。
> L25: - **原生插件包**（适合 Claude Code / Gemini CLI / Codex CLI / Pi / Agent Plugins 1.0 / dsh）：从 GitHub Releases 下载对应插件压缩包，或在源

## 星数曲线

```mermaid
xychart-beta
    title "MicTx/spec-harness 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-30"]
    y-axis "stars" 316 --> 321
    line [317, 318, 320, 320]
```

2026-12-01 317 → 2026-12-30 320（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6fb752422f59` · [字段定义](../../DATASET.md)*
