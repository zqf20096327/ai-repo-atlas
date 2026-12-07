# huang-sh/PiX

⭐ 249 · TypeScript · MPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/huang-sh/PiX) · 个人维护 · 中文 README

**非线性 AI agent 工作台：会话成树，随时分叉且上下文跟随分支**

把 agent 会话组织为图结构：每轮对话是一个节点，任意节点可分叉出新分支，上下文随分支切换，支持最多三列并排对比分支。内嵌 Pi 1.6 运行时，兼容既有 Pi v3 JSONL 会话与 MCP 配置，捆绑文件搜索（fff）与桌面应用控制（computer-use）扩展，并提供 `pix` CLI，GUI 与 CLI 共享同一会话树与后台进程。提供 Windows/macOS/Linux 安装包，安装器自带运行时，无需单独安装 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话为图结构：任意节点分叉、从任一回合并继续、克隆分支做存档点
- 上下文跟随分支，最多三列并排聊天对比不同分支
- 内嵌 Pi 1.6，支持 MCP 配置、Codemode 与工具搜索扩展
- 捆绑 Rust 原生文件搜索与跨平台桌面应用控制扩展

## 适用场景

- 对同一提示尝试多种方案并保留所有分支以便回溯
- 并排对比不同分支的 agent 回答质量
- 在终端中用 CLI 运行和管理 agent 会话任务

## 场景标签

`Agent 框架` `AI 助手` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A non-linear AI agent workbench — sessions are graphs: branch anytime, and context follows the branch
> L11: A PiX session is not a line — it is a graph that keeps growing: every conversation turn is a node, and any node can
> L22: - Sessions are real Pi sessions — no new format — so they remain usable outside PiX.

## 星数曲线

```mermaid
xychart-beta
    title "huang-sh/PiX 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 205 --> 253
    line [209, 235, 238, 239, 240, 242, 244, 245, 246, 247, 248, 247, 248, 249, 249]
```

2026-11-07 209 → 2026-12-07 249（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `661942002c6a` · [字段定义](../../DATASET.md)*
