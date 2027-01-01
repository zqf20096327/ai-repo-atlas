# LetheChen/AgentOps-DSH

⭐ 5 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/LetheChen/AgentOps-DSH) · [官网](https://github.com/LetheChen/AgentOps-DSH-plugins) · 个人维护 · 中文 README

**面向企业的多智能体办公调度与治理工作台**

基于 DeepSeek Harness 构建的开源 AgentOps 发行版（非官方发布）。用户面对一个 Manager 入口，由其拆解意图并把任务派发给知识、问数、OA、运维、日志、任务、编码、内容与调研等受限业务 Agent。工作流支持手动/定时运行并固化为 DAG YAML；凭证加密、连接器授权、运行日志、会话回放构成治理证据链；所有能力以 DSH 插件包装配。处于开发者预览阶段，任务中心、SSH 日志采集与 OA/飞书集成仅部分落地，未来将有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Manager 单入口派发多个受限业务 Agent（知识/问数/OA/运维等）
- 可执行工作流：手动/定时运行，可编写并校验 DAG YAML
- 治理机制：凭证加密、会话回放、控制面审计
- 一切皆插件架构，由 Cordis 驱动

## 适用场景

- 让一个入口统一调度知识库问答与数据库问数
- 把常用办公流程固化为可复用的 DAG 工作流
- 通过企业微信/飞书 Bot 接入办公协作
- 需要运行留痕与会话回放的内部治理场景

## 场景标签

`多智能体` `工作流自动化` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L11: **AgentOps-DSH / SupAgent** 是一个开源的多智能体办公调度与治理工作台。用户只面对一个 Manager，由它把工作派发给知识、问数、OA、运维、日志、任务、编码、内容与调研 Agent。
> L15: - **一个入口，多 Agent 协作**：Manager 负责理解意图、拆解任务并派发给受限业务 Agent。
> L19: - **插件化装配**：所有能力都以 DSH 插件包形式组合，而非堆进单一聊天上下文。

## 星数曲线

```mermaid
xychart-beta
    title "LetheChen/AgentOps-DSH 星数(近 2 点)"
    x-axis ["2026-12-10", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ba1591ad3439` · [字段定义](../../DATASET.md)*
