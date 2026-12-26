# rizwan3d/StemCode

⭐ 32 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rizwan3d/StemCode) · [官网](https://growbitlabs.com/stemcode) · 个人维护

**开发者的本地优先 AI 编程代理，覆盖桌面/终端/IDE/CI**

StemCode 是一个本地优先的 AI 编程代理，在真实本地仓库中运行：理解代码库、规划变更、编辑文件、运行校验、审查 diff，并自动化 PR/MR 评审，覆盖终端 CLI、桌面应用、自托管 Web、VS Code/Visual Studio/JetBrains 插件与 CI（GitHub Actions/GitLab CI/Bitbucket Pipelines）。关键机制包括权限规则与审批提示、可撤销的受追踪编辑、`.stemcode/` 目录中的可版本化命令与项目记忆、LSP 代码智能、子代理委托。支持订阅登录、API key 或本地模型接入；发行物提供 SHA256 校验与构建溯源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一代理体验覆盖 CLI、桌面、Web、IDE 插件与 CI 自动化
- 权限规则、审批提示与可撤销/重做的受追踪文件编辑
- .stemcode/ 文件存储可评审、可提交的命令与项目记忆
- 内置 LSP 代码智能与图感知本地代码库索引

## 适用场景

- 在终端里让代理理解陌生代码库并落地实现方案
- 在 CI 中自动评审团队的 PR 与 MR
- 桌面端带审批与撤销地执行多步代码修改
- 用本地模型在离线环境中运行编程代理

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  Local AI coding agent for desktop, terminal, editor, and CI workflows.
> L52: StemCode is built for practical engineering work. It runs against a real local repository, uses real shells and too
> L293: ## Built For Control

## 星数曲线

```mermaid
xychart-beta
    title "rizwan3d/StemCode 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-27 32 → 2026-12-26 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4560207ef781` · [字段定义](../../DATASET.md)*
