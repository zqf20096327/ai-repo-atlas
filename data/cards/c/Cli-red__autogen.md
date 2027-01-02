# Cli-red/autogen

⭐ 586 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Cli-red/autogen) · [官网](https://cli-red.github.io/autogen/) · 个人维护

**面向 Windows 用户的多智能体 LLM 工作流构建工具参考页**

README 自述为面向 Windows 10/11 的多智能体 LLM 工作流构建工具的参考页，内容以问答体呈现一位后端自动化工程师的日常使用方式：通过工作流图编辑器摆放 user proxy、assistant、code executor 等节点，调整说话者选择规则与系统提示词，在 CodeExecution 节点暂停检查生成脚本，并将图与代理配置导出为 bundle 供 CLI 无头运行。第 57-59 行声明本页为独立撰写、与 Autogen 维护者无关联。未给出安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供工作流图编辑器，支持 user proxy/assistant/code executor 节点编排
- 支持将图与代理配置导出为 bundle 并通过 CLI 无头运行
- 提供 GroupChat 多代理会话与终止条件配置
- 提供对话转录（transcript）日志记录

## 适用场景

- 编排多个 LLM 代理协作处理工单分类与回复起草
- 在图形界面中构建并在 CLI 中复跑多代理工作流
- 审读代理会话转录以调试提示词与交接逻辑

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Autogen - Multi Agent LLM Workflow Builder for Windows 10/11
> L31: I open the workflow graph editor and drop in three nodes: a user proxy, an assistant, and a code executor. Wiring t
> L59: Autogen is an open source project maintained by its contributors, and Microsoft, Visual Studio, Windows, and Python

## 星数曲线

```mermaid
xychart-beta
    title "Cli-red/autogen 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 640
    line [45, 181, 257, 376, 438, 505, 573, 586, 586]
```

2026-12-24 45 → 2027-01-02 586（+541）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `c6f372837558` · [字段定义](../../DATASET.md)*
