# AKzar1el/god-prompt

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AKzar1el/god-prompt) · [官网](https://tomiseregi.si/projects/god-prompt) · 个人维护

**面向 AI 编程助手的统一工程流程系统提示词与技能**

一个约 1,145 行的行为式工作流提示词，以单文件或 Agent Skill 文件夹两种形态分发，安装到 Claude Code、ChatGPT、Codex、Copilot CLI、Gemini 等宿主后使用。任务经自动分类路由到 9 类协议（BUILD/DEBUG/REFACTOR 等），执行遵循三条铁律与渐进式披露的 references 文件，要求完成声明前提供验证证据。不自行运行模型，效果依赖宿主加载情况，README 还给出安装后的激活验证步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 GodPrompt.md（约 41KB）与渐进式披露的 SKILL.md + references 两种部署形态
- 自动检测 9 类任务类型并路由到对应协议
- 三条铁律与完成前验证门（THE GATE）机制
- 支持 Claude Code/ChatGPT/Codex/Gemini/Copilot 等多种宿主的安装路径

## 适用场景

- 给 Claude Code 装上统一的 TDD 与调试工作流
- 在 ChatGPT 项目中复用同一套软件工程流程指令
- 用一条技能替代多套分散的编码技能文件

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: GodPrompt is a 1,145-line behavioral workflow prompt designed to push AI coding assistants toward a disciplined seni
> L20: **The solution:** GodPrompt is one workflow skill. Skill-capable agents can load it when the task matches its descr
> L16: A single portable Agent Skill and system-prompt workflow that replaces 30+ individual skills with one unified syste

## 星数曲线

```mermaid
xychart-beta
    title "AKzar1el/god-prompt 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-23", "2026-12-27", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b9594ca835fb` · [字段定义](../../DATASET.md)*
