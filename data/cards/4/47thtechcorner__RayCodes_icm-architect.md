# 47thtechcorner/RayCodes_icm-architect

⭐ 4 · HTML · 推送 2026-12-07 · [GitHub](https://github.com/47thtechcorner/RayCodes_icm-architect) · [官网](https://youtu.be/n6FWvxymJms) · 个人维护

**用编号文件夹替代多智能体框架的本地 AI 工作流方法**

基于 Interpretable Context Methodology（arXiv:2603.16021）的技能包：以编号文件夹（01_、02_、03_）与 Markdown 状态文件替代多智能体 Python 框架，让单个本地模型按顺序逐步执行隔离文件夹中的阶段。提供三个已测试工作流示例（文件夹整理、分阶段脚本生成、引文核对），支持在文件夹步骤间插入人工审阅门。运行时依赖 Ollama 本地模型，可更换任意小型模型；克隆后可被 Antigravity / Claude Code / Gemini CLI 自动识别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件夹+Markdown 状态文件替代多智能体 Python 框架
- 运行时为 Ollama 本地小模型（qwen2.5:3b 等可换）
- 步骤间人工审阅门：暂停检查/编辑 Markdown 后再继续
- SKILL.md 格式，Claude Code/Gemini CLI/Codex 自动检测

## 适用场景

- 不写 Python 状态图，搭建零代码的多阶段 agent 流水线
- 本地低内存环境下运行小型模型的顺序工作流
- 对提取的引文/摘要逐条对照原文核查

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: > **Replace heavy multi-agent Python frameworks with plain numbered folders and Markdown state files.** Built on th
> L36: > **Note**: You can swap `qwen2.5:3b` with any small local Ollama model (e.g. `llama3.2:3b`, `gemma3:4b`) by settin
> L50: - 🔄 **Zero Vendor Lock-In**: Switch freely between Ollama, Gemini CLI, Claude Code, and Codex using standard `AGENT

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_icm-architect 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f0a59fce1bef` · [字段定义](../../DATASET.md)*
