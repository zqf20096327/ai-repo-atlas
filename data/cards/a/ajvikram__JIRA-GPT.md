# ajvikram/JIRA-GPT

⭐ 27 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ajvikram/JIRA-GPT) · 个人维护

**本地 GPT4All-J 将一句话摘要生成 Jira 用户故事与任务**

基于 Streamlit 的本地运行工具：用户输入一行摘要并选择语言，由本机运行的 GPT4All-J 模型生成用户故事、带起始代码的开发子任务和带测试步骤的测试子任务，可写入 Jira（需 Server/Data Center 与个人访问令牌），并将代码提交推送到 Git 仓库的 feature 分支。模型文件约 3.8 GB，需约 4 GB 磁盘空间。应用无登录机制，README 明确其为 2023 年实验项目，不支持 Jira Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 GPT4All-J，无需 OpenAI API key
- 生成用户故事、起始代码与测试步骤并创建为 Jira 任务
- 自动将生成代码提交到 feature/<ticket> 分支并推送
- 附带与模型对话的 playground 页面

## 适用场景

- 从一句话需求快速生成 Jira 用户故事和子任务
- 在无外网 API 依赖的环境下本地生成起始代码
- 为实验仓库自动创建带代码的功能分支

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Turn a one-line summary into a Jira user story, a dev task with starter code, and a test task with test steps. The t
> L11: Enter a summary, pick a language, and submit. JIRA-GPT then:
> L13: 1. Writes a user story and creates it in Jira.

## 星数曲线

```mermaid
xychart-beta
    title "ajvikram/JIRA-GPT 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-25 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `694cbd7e646b` · [字段定义](../../DATASET.md)*
