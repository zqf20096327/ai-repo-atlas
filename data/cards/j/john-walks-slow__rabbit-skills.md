# john-walks-slow/rabbit-skills

⭐ 31 · TypeScript · 推送 2026-11-20 · [GitHub](https://github.com/john-walks-slow/rabbit-skills) · [官网](https://john-walks-slow.github.io/rabbit-skills/) · 个人维护 · 中文 README

**给 Coding Agent 用的提示词与技能配置套件**

面向 AI 原生项目开发的开源配置套件，内容包含五类系统指令（输出风格、编码/设计/文档规范、协作通例）、四个子代理（网络调研、代码检视、端到端测试、通用困难任务）以及约二十个技能与命令（如多 agent 并发提交隔离、Git Worktree 隔离开发、跨检复核、会话交接）。0.20.0 起移除工作流技能，改以修饰技能按需叠加流程步骤。通过 Release 预构件或 APM CLI 安装到 13 个 runtime 的配置目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 类系统指令 + 4 个子代理 + 约 20 个技能/命令
- APM CLI 一条命令安装到 13 个 runtime
- 子代理机制：deep-researcher/reviewer/e2e-tester/expert
- 支持按代理自定义模型，建议 reviewer/expert 用高级模型

## 适用场景

- 为 Claude 类编码代理配置统一的编码与文档规范
- 在多 agent 并发开发中只提交自己改动的文件
- 用子代理做代码检视和端到端测试
- 总结会话上下文用于团队交接

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: 轻量、松弛、有效的 Coding Agent 配置套件。适合中等规模的 AI 原生项目开发。
> L23: 一套写得不错的基础提示词；一套文档格式约定；一些能够强化工作深度的子代理和修饰器技能；一组通用辅助技能。
> L37: 全局安装到所有支持用户级目录的工具（13 个 runtime）：

## 星数曲线

```mermaid
xychart-beta
    title "john-walks-slow/rabbit-skills 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-21", "2026-12-25"]
    y-axis "stars" 27 --> 32
    line [28, 30, 31, 31]
```

2026-11-26 28 → 2026-12-25 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `62ce7ef40c5b` · [字段定义](../../DATASET.md)*
