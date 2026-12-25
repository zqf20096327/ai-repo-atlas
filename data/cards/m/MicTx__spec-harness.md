# MicTx/spec-harness

⭐ 320 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/MicTx/spec-harness) · 个人维护 · 中文 README

**给 AI 编程智能体用的两相任务包工作流 CLI**

以 CLI/插件形式安装到多个 Agent 宿主的任务包工作流工具：先冻结目标与验收，再按证据执行、恢复和交付，通过 Git 门禁（freeze、worktree、推送授权）管理长期改动。提供单一 /spec 入口路由规划、续跑、修复、检查、推送等子意图，支持 /spec doctor 运行时自检、update 更新与国内镜像，并从任务包与 Git 记录学习业务级 skill。代码许可为 PolyForm Noncommercial，商业使用需另行授权。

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

- 两相工作流：先冻结目标与验收，再按证据执行交付
- 单一 /spec 入口路由 plan/run/repair/check/push 等子意图
- 自动探测并安装到多个 Agent 宿主，含宿主 hook 写入与备份
- 提供 update 命令与国内镜像源（--source china）

## 适用场景

- 让 AI 编程智能体按可验证范围和证据门禁处理长期改动
- 管理智能体任务包的规划、恢复与授权推送交付
- 在 Claude Code/Gemini CLI/Codex 等宿主中统一工作流规范

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 AI 编程智能体的两相任务包工作流：先冻结目标和验收，再按证据执行、恢复和交付。
> L25: - **原生插件包**（适合 Claude Code / Gemini CLI / Codex CLI / Pi / Agent Plugins 1.0 / dsh）：从 GitHub Releases 下载对应插件压缩包，或在源

## 星数曲线

```mermaid
xychart-beta
    title "MicTx/spec-harness 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-25"]
    y-axis "stars" 315 --> 321
    line [316, 317, 318, 320, 320]
```

2026-11-26 316 → 2026-12-25 320（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `24909a791c4c` · [字段定义](../../DATASET.md)*
