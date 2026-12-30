# cesarmiguelvillegasflores/qode.cli

⭐ 8 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cesarmiguelvillegasflores/qode.cli) · 个人维护

**终端内的 AI 编码工作台：并行 agent、变更审查与逐行讲解**

基于 pi 构建的终端 TUI 工具，定位为给 AI 模型提供工具、权限与界面的 harness。用户在项目内以自然语言发起编码任务，内置的 null 引导员逐行讲解 AI 所做改动；支持 Plan/Manual/Auto 三种权限模式、多子代理协作、每角色独立模型配置、技能/MCP 服务器/插件管理，以及编辑器、lazygit、后台进程面板集成。需 Node.js 22.19+ 与 git，模型需账户或本地模型。README 声明处于活跃开发期，命令与配置可能随版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- null 引导员逐行/按选中行讲解 AI 改动，附带终端内教学主题
- Plan/Manual/Auto 权限模式，Auto 模式由第二模型检查危险操作
- 子代理体系：explorer/writer/verifier/reviewer，可按角色配模型
- 终端内管理技能、MCP 服务器与插件，含 skill-creator 技能

## 适用场景

- 在终端里让 AI agent 直接在我的项目中完成编码任务
- 让 AI 逐行解释它写的代码，边用边学 agent/token/MCP 概念
- 并行运行多个子代理并分角色指定不同模型
- 用权限模式控制 agent 能自主执行多少操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: qode.cli is a pi-native workspace for AI-assisted development, bringing parallel coding agents, live tasks, Git diff
> L29: For whoever uses it, it is a coding agent. Inside, it is a *harness*: the program that gives an AI model its tools,
> L36: npm install -g qode.cli


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c6cf84264130` · [字段定义](../../DATASET.md)*
