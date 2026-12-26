# josephgoksu/TaskWing

⭐ 90 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/josephgoksu/TaskWing) · [官网](https://taskwing.app) · 个人维护

**给编码 agent 的任务编排 CLI：并行沙箱构建并产出草稿 PR**

Go 编写的命令行工具，将一个编码任务拆分为互不重叠的文件路径，在并行沙箱（boat 或 Docker）中由多个 agent 分工构建，用独立会话预先编写、agent 不可见的隐藏验收测试做合并后验证，最终从本机推送一个带考试结果与成本的草稿 PR。依赖本机的 bash、git、claude CLI 与 gh。含 bug 证明与修复的 hunt 子命令。README 标注状态为 early。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务按非重叠路径拆分，多 agent 并行沙箱构建
- 隐藏验收测试机制：作者看不到的测试验证产出
- sandbox 内不见真实 API key，登录留在本机代理后
- 提供 skill.md 供 Claude Code/Codex 等直接安装使用

## 适用场景

- 把跨多文件/多包的任务交给多个 agent 并行完成
- 用 agent 无法预见的测试来验证其改动并产出草稿 PR
- 用 hunt 子命令证明并修复指定代码区域的 bug

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One coding task in. Parallel sandboxed agents. Verified by a hidden exam. One draft PR out.
> L35: 1. **Plan and hidden exam:** your own Claude (or any agent) splits the task into separate paths. A fresh session wr
> L36: 2. **Parallel build:** one sandbox (`boat` or `docker`) and one agent per piece, all the same or mixed (`--route`).

## 星数曲线

```mermaid
xychart-beta
    title "josephgoksu/TaskWing 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 88 --> 91
    line [89, 90, 90]
```

2026-11-27 89 → 2026-12-26 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `290e5a339374` · [字段定义](../../DATASET.md)*
