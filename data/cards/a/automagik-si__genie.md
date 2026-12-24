# automagik-si/genie

⭐ 352 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/automagik-si/genie) · [官网](https://docs.automagik.si/t/genie) · 组织维护

**给开发者的 CLI 编码 agent 工作流：从任务到 PR 的门控流水线**

Genie 是一个 CLI 工具与技能集合：用户给出一个已决任务（wish），它在独立 worktree 中构建、运行仓库自身的检查、由未参与编码的 agent 审查该提交并开出 PR，合并权保留在用户手中。更大的工作走 brainstorm→wish→work→review 循环，每道门由独立 agent 把关。设计与计划以 markdown 存于仓库 git 中，任务状态存于每仓库一个 SQLite 文件，可看板查看。共 18 个技能、12 个保存的工作流。安装签名二进制（Linux/Apple Silicon macOS），Windows 不支持；作者自称不适合小型明显修改、大型计划与不信任的仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- wish 全流程：检查→worktree 构建→独立审查→PR，合并由用户决定
- 设计与计划以 markdown 存于 git，任务状态存于单 SQLite 文件并支持看板
- 18 个技能与 12 个保存的工作流，可装到检测到的多个 agent 的技能目录
- 发布物经 cosign 签名与 SLSA 溯源，genie update 离线校验

## 适用场景

- 把一个已决定的代码任务交给 agent，拿到可审查的 PR 再合并
- 用 brainstorm/review 技能做带评审门控的设计与计划
- 为重复性开发流程保存工作流并按同一方式重跑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Claude Code runs it as `/wish`, Codex as `$wish`, and other agents by name. Docs · Skills · Discord
> L29: Designs and plans stay in your repository as markdown, with the reviews that approved them, so the next agent you u

## 星数曲线

```mermaid
xychart-beta
    title "automagik-si/genie 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 351 --> 355
    line [354, 353, 352, 353, 352, 352]
```

2026-11-25 354 → 2026-12-24 352（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `12df81ac72f1` · [字段定义](../../DATASET.md)*
