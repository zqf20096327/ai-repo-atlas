# lizhiyao/oh-my-knowledge

⭐ 27 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lizhiyao/oh-my-knowledge) · [官网](https://oh-my-knowledge.pages.dev) · 个人维护 · 中文 README

**面向 agent 用户的知识管理与评估框架**

OMK 是一个以 CLI 与 Studio（本地 Web 界面）形式提供的知识工程工具：从工作记录中抽取候选知识，审核来源与条件，持续修订并生成 skills/prompts 等载体；提供 artifact 版本对比、受控条件评估（bootstrap CI、Krippendorff's alpha 等主题标签）、MCP 反馈与 DSH 插件集成。要求 Node.js ≥22，通过 npm 全局安装；抽取与评估需先配置已认证的模型运行时。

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

- 从本地工作记录抽取候选知识并维护来源可追溯、可修订的知识库
- 生成 skills/prompts 等知识载体，供不同 agent 复用
- artifact 版本对比与受控条件评估（evaluation-as-code）
- 提供 Studio Web 界面与 CLI（omk know extract 等）两种使用方式

## 适用场景

- 把日常 agent 协作中的经验沉淀为可复用的知识条目
- 在知识变更后对生成的 skill/prompt 做受控对比评估
- 在 agent 或 DSH 内通过官方 Skill 与插件接入知识库

## 场景标签

`模型评测` `知识库管理` · 领域:评测与运维

## 证据(README 行号)

> L11: OMK helps people and agents build, maintain, and reuse valuable knowledge: turn insights, methods, and the reasonin
> L13: For agent users and AI application developers, extract candidates from selected work records, review sources and co
> L43: - **Use OMK inside agents or DSH**: install the official Skill, submit MCP feedback, or use the DSH host plugin.

## 星数曲线

```mermaid
xychart-beta
    title "lizhiyao/oh-my-knowledge 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-10", "2026-12-23"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-24 25 → 2026-12-23 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `00ce0b513eab` · [字段定义](../../DATASET.md)*
