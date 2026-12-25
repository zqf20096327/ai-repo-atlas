# bonc-ai/cogseed

⭐ 21 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bonc-ai/cogseed) · [官网](https://cogseed.ai) · 组织维护 · 中文 README

**个人伴侣 Agent：将确认后的经验转为可复用认知资产**

Electron 桌面端 Agent 工作区，在任务完成后提取偏好、约束与有效做法作为候选经验，用户确认后生成带来源、版本与作用域的认知资产，并在后续相关任务或切换到其他受支持本地 Agent 时按需注入复用；支持 Claude Code、Codex 等本地 CLI 之间的任务进度延续，含 Commander 多 Agent 协作、Skills/MCP 连接器与知识库扩展，以及与 IEEE P3394 Gateway 的互操作。本地 Agent 需用户自行安装登录；经验提取需配置模型密钥或可用本地 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经验候选需用户确认，资产保留来源、版本与作用域，可编辑、暂停或撤销
- 跨 Agent 任务延续：在不同受支持 CLI 间携带目标、进度与认知资产
- KSTAR 学习循环：预期结果→执行→反馈→捕获经验
- Skills/MCP 连接器可在应用内安装，无需改源码

## 适用场景

- 让新接手的本地 Agent 不再重复解释项目规则与偏好
- 从 Codex 切换到 Claude Code 时继续未完成的任务
- 沉淀个人工作流并按作用域控制哪些任务可检索

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **CogSeed is your personal companion agent.**
> L175: CogSeed saves task goals, workspace, completed progress, known constraints, and execution evidence. A second agent
> L204: ## 🛠 Build on CogSeed

## 星数曲线

```mermaid
xychart-beta
    title "bonc-ai/cogseed 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-25"]
    y-axis "stars" 18 --> 22
    line [19, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `faa54bb1d85e` · [字段定义](../../DATASET.md)*
