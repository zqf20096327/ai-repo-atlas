# qode-tech/qode.cli

⭐ 10 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/qode-tech/qode.cli) · 个人维护 · 中文 README

**终端里的 AI 辅助开发工作区：并行编码代理与变更讲解**

构建在 pi 之上的终端 TUI 编码代理工作区，定位为给模型提供工具、权限与界面的 harness。提供并行子代理（探索者/写作者/校验者/评审者，可按角色配置模型）、任务文档与分支流程、未提交变更的整屏审查（Ctrl+R）、逐行讲解代理 null、权限模式切换（Plan/Manual/Auto，Auto 由第二模型拦截危险操作）、技能/MCP 服务器/插件管理、本地语音转写与会话摘要。需 Node.js 22.19+ 与 git，npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 并行子代理面板：探索者、写作者、校验者、评审者，各角色可选模型
- Ctrl+R 全屏审查未提交变更，null 代理逐行讲解 AI 改动
- Plan/Manual/Auto 三种权限模式，Auto 由第二模型检查危险操作
- 内置技能、MCP 服务器与插件的安装管理（Alt+E）

## 适用场景

- 在终端里让 AI 代理并行完成项目中的编码任务
- 审查并理解 AI 生成的代码变更，选中不懂的行提问
- 为不同子代理角色分配不同模型并监督其运行
- 在终端内管理技能、MCP 服务器和插件扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: qode.cli is a pi-native workspace for AI-assisted development, bringing parallel coding agents, live tasks, Git diff
> L29: For whoever uses it, it is a coding agent. Inside, it is a *harness*: the program that gives an AI model its tools,
> L51: 2. Connect a provider with `/login` and choose the model with `/model`.

## 星数曲线

```mermaid
xychart-beta
    title "qode-tech/qode.cli 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-31 8 → 2027-01-02 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `96849f030ac3` · [字段定义](../../DATASET.md)*
