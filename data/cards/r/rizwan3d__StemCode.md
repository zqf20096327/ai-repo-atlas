# rizwan3d/StemCode

⭐ 32 · C# · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/rizwan3d/StemCode) · [官网](https://growbitlabs.com/stemcode) · 个人维护

**本地优先的 AI 编码 agent，覆盖桌面/终端/IDE/CI 代码评审**

StemCode 是一个面向工程实践的本地优先 AI 编码 agent：在真实本地仓库中理解代码、制定实现计划、编辑文件、运行校验、评审 diff，并在 GitHub Actions/GitLab CI/Bitbucket Pipelines 中自动评审 PR/MR。提供桌面应用、CLI、VS Code/Visual Studio 扩展、JetBrains 插件（经 ACP 驱动）等多种形态；权限规则与审批提示控制敏感操作，团队命令与项目记忆保存在可提交的 .stemcode/ 文件中；支持订阅登录、API key 与本地模型接入，带 .NET/JS/Python SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用、CLI、VS Code/Visual Studio/JetBrains 多形态复用同一 agent
- 权限规则、审批提示与可撤销的追踪式文件编辑
- .stemcode/commands 与 .stemcode/memory 以可版本化文件保存命令与记忆
- CI 中自动评审 PR/MR，发布带 SHA256 校验与构建证明

## 适用场景

- 在终端里对当前仓库做交互式实现与重构
- 让 CI 自动评审团队提交的 PR/MR
- 在 VS Code 内对话式修改代码并应用 diff 建议
- 接入本地模型在离线环境下使用编码 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Local AI coding agent for desktop, terminal, editor, and CI workflows.
> L7:  StemCode helps you understand a repository, plan a change, edit files, run validation, review diffs, and automate p
> L269: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "rizwan3d/StemCode 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `18afc5f1a1ba` · [字段定义](../../DATASET.md)*
