# google/elephant-goldfish-model

⭐ 27,578 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/google/elephant-goldfish-model) · [官网](https://egm.dev) · 组织维护

**AI 编码助手的插件：用“大象/金鱼”角色分工设计与评审软件方案**

EGM 是面向 AI 编码助手的开源插件，围绕软件设计文档工作流：Elephant 角色持有项目上下文并起草规格，Goldfish 评审角色在不携带先前对话的新子代理上下文中审查草稿及引用源码，用于暴露未声明假设与盲点。提供 brainstorm、draft、review、drift report、bootstrap、lite 等技能，评审分阶段写出报告文件并等待用户决定。要求会话能创建新子代理，否则停止评审；不能替代代码评审或测试。支持 Antigravity、Claude Code、Codex 等宿主安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Goldfish 评审在无先前对话的新子代理上下文中进行
- 分阶段评审并输出报告文件，由用户决定是否继续
- drift report 将文档与当前源码比对生成差异报告
- 覆盖 Antigravity CLI、Claude Code、Codex CLI 的安装命令

## 适用场景

- 让无上下文的评审代理审查我的设计文档与 PR 计划
- 在实现前通过头脑风暴到草稿到评审的流程确定规格
- 定期检查已入库设计文档与代码的漂移

## 场景标签

`多智能体` `提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Develop ideas with context and review documents with fresh eyes. EGM is an open-source plugin for AI assistants.
> L13: **Elephant** holds your project context and drafts the specification. **Goldfish** reviewers examine the draft and 
> L32: Choose your coding agent. Install the complete plugin so its skills can read the reviewer prompts and document stan

## 星数曲线

```mermaid
xychart-beta
    title "google/elephant-goldfish-model 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 20487 --> 28116
    line [21122, 21420, 21665, 21901, 22129, 22437, 23022, 23209, 23380, 23645, 23983, 24251, 24508, 24696, 24956, 25259, 25492, 25898, 26452, 26661, 26848, 26961, 27066, 27228, 27323, 27481]
```

2026-11-19 21,122 → 2026-12-18 27,481（+6,359）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `117d77c9e640` · [字段定义](../../DATASET.md)*
