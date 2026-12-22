# voytas75/AIPSTeam

⭐ 20 · PowerShell · MIT · 推送 2026-11-16 · [GitHub](https://github.com/voytas75/AIPSTeam) · [官网](https://www.powershellgallery.com/packages/AIPSTeam) · 个人维护

**为 PowerShell 开发者用多 AI Agent 协作生成脚本草稿**

AIPSTeam 是一个 PowerShell 脚本，把用户的项目描述或现有脚本转为代码草稿：模拟一个团队角色（Manager、Developer 等）依次提出需求、生成代码、编写文档并给出评审反馈，最后用 PSScriptAnalyzer 做静态分析，结果写入带时间戳的运行目录并支持 Project.xml 恢复。后端支持 Azure OpenAI、Ollama、LM Studio 与 llama.cpp，可选 RAG 网页检索。脚本本身不执行生成的代码，Beta 阶段产出需人工审查，提示词与检索内容会发送到所选提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模拟多角色 AI Agent 团队产出需求、代码、文档与评审
- 支持 Azure OpenAI、Ollama、LM Studio、llama.cpp 多后端
- 集成 PSScriptAnalyzer 静态分析并输出验证结果
- 可选 RAG 网页检索与运行状态保存/恢复机制

## 适用场景

- 把一段项目描述快速转成 PowerShell 脚本草稿
- 为现有脚本补充文档与评审意见
- 在本地 Ollama/LM Studio 后端下离线生成代码草稿

## 场景标签

`多智能体` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: AIPSTeam helps PowerShell builders and automation engineers turn a project description or existing script into a dra
> L7: **Beta:** generated code requires human review and testing. AIPSTeam does not execute the generated script. Model qu

## 星数曲线

```mermaid
xychart-beta
    title "voytas75/AIPSTeam 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dbb3f05dc07b` · [字段定义](../../DATASET.md)*
