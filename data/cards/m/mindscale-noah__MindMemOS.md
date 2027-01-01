# mindscale-noah/MindMemOS

⭐ 907 · Python · 推送 2026-12-31 · [GitHub](https://github.com/mindscale-noah/MindMemOS) · [官网](https://mindmemos.cn) · 组织维护 · 中文 README

**给 AI Agent 提供可跨框架复用的长期记忆与技能管理服务**

MindMemOS 由 Memory 与 Skill 两个独立服务组成：Memory 持久化用户画像、偏好、项目事实等，支持 schema 学习、离线整合与反馈优化的自进化机制，多模态模式可存取图文；Skill 服务负责技能注册、版本管理、执行轨迹打分、Skill 图构建与组合推荐，并提供 TreeSkill/Skill-Forest 训练。通过 Python SDK、CLI 以及 OpenClaw、DeepSeek Harness 插件在交互前检索注入记忆、事后回写对话。MIT 许可，提供官网控制台账号体系，也可用 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Memory/Skill 双服务架构，SDK 与 CLI 统一接入
- OpenClaw 与 DeepSeek Harness 官方插件，交互前检索记忆、事后回写
- Skill 版本管理与执行轨迹评分，Skill 图推荐技能组合
- 自托管路径基于 uv + Docker Compose，后端依赖 Qdrant/Neo4j

## 适用场景

- 让多个 Agent 框架共享同一份长期记忆资产
- 为团队沉淀和版本化管理可复用的 Agent 技能
- 离线训练或演化 Skill 以提升特定任务表现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give AI agents long-term memory and Skills they can reuse and improve.**
> L57: - **Portable across agents**: Persist user profiles, preferences, project facts, tool experience, and skill candida
> L71: |`src/mindmemos`|Memory read, write, search, feedback, and consolidation|Memory HTTP API|Qdrant **and** Neo4j, S3 *

## 星数曲线

```mermaid
xychart-beta
    title "mindscale-noah/MindMemOS 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 902 --> 944
    line [939, 941, 939, 911, 910, 911, 907, 906, 905, 907, 907]
```

2026-12-02 939 → 2027-01-01 907（-32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5a4020746eb7` · [字段定义](../../DATASET.md)*
