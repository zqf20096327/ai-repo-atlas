# gambit-agent/Gambit

⭐ 43 · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gambit-agent/Gambit) · [官网](https://gambit-docs.vercel.app) · 组织维护

**终端里的编码 agent CLI：多模型接入、多 agent 协作与文件级撤销**

一个不足 20 MB 的终端 agent 程序：读取并编辑代码、运行命令、把任务分派给其他 agent，模型由用户选择。支持单 agent、共享任务列表的团队以及可并行的 swarm 模式，swarm 会派未参与编写的 agent 复核结果。权限方面提供信任目录机制、命令级规则、可选的二次模型审查与 Linux/WSL 沙箱；Esc Esc 可撤销消息及其文件改动。程序本身用 Blood 语言编写，通过 /import 可迁移 Claude Code 的既有配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 OpenRouter、OpenAI、Anthropic、Amazon Bedrock 及任意 OpenAI 兼容服务器或本地 LM Studio/Ollama
- swarm/团队模式：多个 agent 共享任务列表并由其他 agent 复核结果
- Esc Esc 撤销消息及其引发的文件改动；费用逐会话/逐 agent 可见并可设上限
- 支持 gambit -p 脚本调用、ACP 编辑器接入与 GitHub Actions PR 审查

## 适用场景

- 在终端让 agent 读取并修改代码、修构建错误
- 对代码改动做提交前的多 agent 交叉审查
- 在 GitHub Actions 中对 pull request 运行审查
- 通过 ACP 在 Zed 等编辑器中使用编码 agent

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L12: Gambit reads and edits your code, runs commands, and hands work to other agents, with the model you choose. It is o
> L14: - **Any model.** OpenRouter, OpenAI, Anthropic, ChatGPT Plus/Pro, Z.AI Coding Plan, Amazon Bedrock, any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "gambit-agent/Gambit 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 46
    line [13, 41, 43, 43]
```

2026-12-30 13 → 2027-01-02 43（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4e1ada58feee` · [字段定义](../../DATASET.md)*
