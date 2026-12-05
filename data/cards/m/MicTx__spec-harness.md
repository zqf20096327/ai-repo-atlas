# MicTx/spec-harness

⭐ 318 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/MicTx/spec-harness) · 个人维护 · 中文 README

**给 AI 编程智能体的任务包工作流：冻结目标、证据门禁、Git 交付**

以两相任务包方式组织 AI 智能体的长期改动：规划阶段冻结目标与验收标准，执行阶段按证据推进，交付时通过 Git 门禁（worktree、hook、归档包）。提供单一 /spec 技能入口及 plan/run/repair/check/push/doctor/status/purge 子命令，支持断点恢复与动态续跑。安装器自动探测宿主并写入 hook，支持国内镜像更新。代码采用 PolyForm Noncommercial 许可，商业使用需另行授权。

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

- 两相任务包工作流：先冻结目标与验收，再按证据执行与交付
- 单一 /spec 入口含 plan/run/repair/check/push/doctor/status/purge 子命令
- 安装器自动探测宿主，备份旧文件、只替换自身 hook
- 更新命令支持 GitHub 失败时自动切换国内镜像

## 适用场景

- 用任务包和验收门禁约束 AI 智能体的长期改动
- 跨多个编程智能体宿主统一工作流入口
- 管理智能体产出的证据记录与 Git 交付授权

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 AI 编程智能体的两相任务包工作流：先冻结目标和验收，再按证据执行、恢复和交付。
> L13: 需要 Python 3.9+、Git、Bash，以及能读写项目并执行命令的宿主。
> L25: - **原生插件包**（适合 Claude Code / Gemini CLI / Codex CLI / Pi / Agent Plugins 1.0 / dsh）：从 GitHub Releases 下载对应插件压缩包，或在源

## 星数曲线

```mermaid
xychart-beta
    title "MicTx/spec-harness 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-05"]
    y-axis "stars" 0 --> 348
    line [31, 10, 285, 297, 300, 302, 307, 310, 311, 312, 313, 314, 316, 317, 318, 318]
```

2026-11-02 31 → 2026-12-05 318（+287）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `775146585e84` · [字段定义](../../DATASET.md)*
