# athasdev/athas

⭐ 3,375 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/athasdev/athas) · [官网](https://athas.dev) · 组织维护

**面向 AI agent 的跨平台工作区：编辑器+agent 接入+Git 审查**

用 Rust 与 GPUI 构建的跨平台（macOS/Windows/Linux）代码编辑器与工作区，核心用途是让用户接入 Codex、Claude Code 等外部 agent（或用自有 API key / 本地模型使用 Athas Agent），并选择命令在本地、Docker、SSH 或 E2B/Daytona/Boat 沙箱中运行。提供 diff 审查、逐条采纳/拒绝编辑、终端运行测试与 Git 暂存；原生编辑器包含语言服务器、Vim 键绑定、数据库查看器与协作工具。可本地离线使用，外部 agent、模型与云沙箱可能需要各自的订阅或费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Codex、Claude Code 等多 agent，支持自有 API key 或本地模型
- 命令可在本地、Docker、SSH 或 E2B/Daytona/Boat 沙箱执行
- diff 审查、逐条编辑采纳/拒绝与 Git 暂存
- 原生编辑器含语言服务器、Vim 键绑定与数据库查看器

## 适用场景

- 在统一工作区里运行多个 AI 编码 agent 并审查其改动
- 让 agent 在 Docker/SSH/云沙箱等不同环境中执行命令
- 作为带 Vim 键绑定与语言服务器的日常代码编辑器
- 团队通过托管模式与扩展白名单管理可用集成

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  A free, open-source workspace for AI agents on macOS, Windows, and Linux.
> L13: - **Work directly in the project.** The native editor includes language servers, Vim bindings, database viewers, an

## 星数曲线

```mermaid
xychart-beta
    title "athasdev/athas 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3208 --> 3385
    line [3222, 3277, 3287, 3289, 3293, 3297, 3299, 3302, 3307, 3316, 3317, 3319, 3320, 3323, 3329, 3333, 3335, 3340, 3342, 3347, 3352, 3357, 3361, 3366, 3369, 3371]
```

2026-11-25 3,222 → 2026-12-24 3,371（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8b4d12b583e8` · [字段定义](../../DATASET.md)*
