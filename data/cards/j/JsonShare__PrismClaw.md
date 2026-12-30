# JsonShare/PrismClaw

⭐ 103 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JsonShare/PrismClaw) · [官网](https://jsonshare.github.io/PrismClaw/) · 组织维护 · 中文 README

**面向医疗/法律等机构私有化部署的多 Agent 办公平台**

基于 B/S 架构的私有化部署 AI Agent 平台：系统运行在机构内网服务器，员工通过浏览器使用，无需装客户端。内置医疗与法律两个工作台（病历翻译、病历整理、文书起草、合同审查、法规检索）及通用助手，任务以可交付文件（Word/PDF/HTML 等）结束。提供 39 个专家包、12 个文件类技能、四级记忆、定时任务与多用户隔离；含敏感信息检查、审批拦截、审计回滚与一键熔断等机制。部署与架构细节另见技术文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 私有化部署、B/S 架构，支持完全断网运行与敏感信息外出检查
- 内置 39 个专家包（18 医疗 + 21 法律）与 12 个文件产出类技能
- 任务产出可签署归档的文件，修改留痕可一键回滚
- 多用户隔离、定时任务、四级记忆与外部工具集中管控

## 适用场景

- 医院内做病历中英翻译与出院/检验报告整理
- 律所起草 25 类诉讼文书与合同审查
- 在纯内网环境运行 AI 助手并留存审计日志
- 按自有业务场景装配定制工作台

## 场景标签

`Agent 框架` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: PrismClaw is an **AI Agent platform for private, in-house deployment**, built on a B/S architecture: the whole syst
> L17: It is built for every organization where "data cannot leave the premises, yet AI must do real work" — hospitals, la
> L46: |Task execution|The AI works through a complete "take the job — do the job — hand over the job" flow. Complex tasks

## 星数曲线

```mermaid
xychart-beta
    title "JsonShare/PrismClaw 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 113
    line [3, 4, 13, 19, 26, 41, 45, 54, 62, 76, 82, 103]
```

2026-12-10 3 → 2026-12-30 103（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0104f98cccc8` · [字段定义](../../DATASET.md)*
