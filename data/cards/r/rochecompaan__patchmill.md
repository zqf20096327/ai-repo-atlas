# rochecompaan/patchmill

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/rochecompaan/patchmill) · [官网](https://patchmill.dev) · 个人维护

**把 issue 转成 pull request 的 agent 驱动软件工厂**

Patchmill 在本地仓库克隆中运行，调用 AI 编码 agent（Pi）读取 issue、撰写设计与实现计划、编写代码并开出 pull request，用户负责审查与合并。核心程序只负责启动 agent、认领 issue 和检查结果；工作流由 Markdown 格式的 Skills 指令文件定义，可编辑或替换。支持 GitHub（gh CLI）与 Forgejo/Gitea（tea CLI），提供 planning gate 审批门、无人值守 run 循环、SQLite 事件账本、交互式 Pi 控制台和 Web board。需 Node.js 24+、Git 2.38+ 及已登录的宿主 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue→triage→plan→implement→PR 的全流程标签驱动状态机（agent-ready/in-progress/agent-done 等）
- Skills（Markdown 指令文件）与内核分离，工作流可自定义
- planning gate 可在写代码前要求人工合并 spec/plan 审批 PR
- run-once/run/dry-run/plan-only/--interactive 多种运行模式与 systemd 示例

## 适用场景

- 让 agent 按批次把 issue tracker 中标记好的 issue 自动实现成 PR
- 在写代码前通过 planning gate 人工审批设计文档与计划
- 无人值守循环跑 issue 队列并自动解决与基分支的冲突
- 通过交互式控制台与 agent 协作完成单个 issue 的规划与实现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Patchmill turns issues in your issue tracker into pull requests. It uses an AI
> L45: Patchmill has two parts. A small kernel (the core program) starts Pi, claims

## 星数曲线

```mermaid
xychart-beta
    title "rochecompaan/patchmill 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-30"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-12-01 23 → 2026-12-30 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b49dcff50387` · [字段定义](../../DATASET.md)*
