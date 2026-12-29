# gsVAM/SuperEGM

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/gsVAM/SuperEGM) · 个人维护

**把 Claude Code 变成多 agent 软件团队的插件**

SuperEGM 是一个 Claude Code 插件，在其上组织一组 agent 完成从想法到合并的软件开发流程：agents 协作头脑风暴出书面设计，由未见过对话上下文的隔离 reviewer 多轮评审，批准后按工作单元生成 GitHub issue，并行 builder 在各自分支上以测试先行方式实现并各自开 pull request，每个 PR 再经 foreman 与 CI 复核。合并权限通过仓库 ruleset 限制为用户本人，agent 提交以独立 GitHub App 身份进行。依赖 Claude Code、GitHub、gh CLI、python3，不可脱离该平台使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离评审机制：spec 由从未见过对话的 reviewer 评审并按哈希冻结
- 并行 builder 各自分支测试先行开发，foreman 复核每个 PR
- 仓库 ruleset 保证只有用户能合并，agent 以 GitHub App 身份提交
- 可选接入第二模型供应商的 GPT reviewer 与 judge

## 适用场景

- 在 GitHub 仓库中用多 agent 流程从想法走到已评审的 PR
- 让多个 builder 并行完成拆分后的工作单元
- 要求 AI 产出的代码必须经隔离评审且由人工合并

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The Super Elephant-Goldfish Model · one Claude Code plugin, from an idea to merged pull requests
> L11:  A Claude Code plugin
> L16: SuperEGM turns Claude Code into a small, disciplined software team that works in your GitHub repository. You descri

## 星数曲线

```mermaid
xychart-beta
    title "gsVAM/SuperEGM 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-29"]
    y-axis "stars" 2 --> 23
    line [3, 18, 19, 20, 21, 22, 22]
```

2026-12-02 3 → 2026-12-29 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9cb304b7ad9d` · [字段定义](../../DATASET.md)*
