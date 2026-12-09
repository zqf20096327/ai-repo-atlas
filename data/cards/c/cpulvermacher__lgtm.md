# cpulvermacher/lgtm

⭐ 32 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cpulvermacher/lgtm) · [官网](https://marketplace.visualstudio.com/items?itemName=cpulvermacher.lgtm) · 个人维护

**用 GitHub Copilot Chat 审查 PR 与 git 变更的 VS Code 扩展**

一个 Visual Studio Code 扩展，通过命令面板或聊天中的 /review 命令启动代码审查，审查结果按文件分组、按严重程度排序显示在 Chat 侧边栏，可点击行号跳转。支持配合 GitHub Pull Requests 与 Bitbucket 扩展审查 PR，提供 agent 模式工具（#review/#reviewStaged/#reviewUnstaged），并可经隐藏命令 lgtm.reviewChanges 被其他扩展编程调用。依赖 VS Code 中可用的语言模型（默认 Copilot Chat），大型变更集可能触发模型速率限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 审查评论按文件分组、按严重程度排序，可点击行号跳转
- 提供 agent 模式工具：#review、#reviewStaged、#reviewUnstaged
- 隐藏命令 lgtm.reviewChanges 供扩展编程调用并返回结构化结果
- 支持 AGENTS.md 项目上下文文件与自定义审查指令

## 适用场景

- 合并前用 Copilot Chat 审查拉取请求
- 在 agent 工作流中让 AI 审查暂存/未暂存改动并自动修复
- 以指定 git ref（分支/标签/提交）之间的差异为对象发起审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Use GitHub Copilot Chat to review pull requests or source code changes in Git, and catch bugs, areas for improvement
> L13: After starting a review with `LGTM: Start Code Review...`, LGTM will print review comments grouped by file and sort
> L51: - **Only Copilot Required**: Defaults to using Copilot Chat for reviewing changes. Both free and paid plans are sup

## 星数曲线

```mermaid
xychart-beta
    title "cpulvermacher/lgtm 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `66e3c2dc3028` · [字段定义](../../DATASET.md)*
