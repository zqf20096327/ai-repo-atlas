# carbon-design-system/Carbon-Monitor

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/carbon-design-system/Carbon-Monitor) · 组织维护

**IBM Carbon 仓库的 agentic AI PR 审查与 agent 调度框架**

对 carbon-design-system/carbon 与 carbon-ai-chat 的开放 PR 运行 AI CLI agent 审查：抓取开放 PR 并打包 diff，默认用 IBM Bob（或 Claude Code CLI）执行审查，Carbon 特定声明经 Carbon MCP 工具核验，结果以 inline 评论加总结的方式发回 PR，并附三级建议与四级严重度分类。同时是一个可复用的 agent 运行框架：在 IBM Cloud Code Engine 上定时并行运行、单次消费上限、Web 控制台、Elasticsearch 遥测与 Slack 摘要，另附 skill 引导用户改造成其他仓库或其他任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IBM Bob 与 Claude Code 双 agent，环境变量一键切换
- 每条 Carbon 特定声明经 Carbon MCP（code_search/docs_search 等）核验
- 定时调度、每 run 消费上限、Elasticsearch 遥测与 Slack 摘要
- 附 carbon-monitor-adapt-harness skill，引导改造到其他仓库或任务

## 适用场景

- 为 Carbon 系仓库自动审查每个开放 PR 并留下分级结论
- 把定时运行 agent 的框架复用到自己的仓库或 Jira/ServiceNow 类任务
- 在 Slack 与 Kibana 面板跟踪审查运行与花费

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Agentic AI pull request reviews, grounded by Carbon MCP.**
> L10: CLI agent (IBM Bob by default, or Claude), every Carbon-specific claim (component
> L14: instead. It is also a harness for running any agent on a schedule in IBM Cloud, with cost

## 星数曲线

```mermaid
xychart-beta
    title "carbon-design-system/Carbon-Monitor 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-04", "2026-12-09"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-10 33 → 2026-12-09 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `0dcf31dbf329` · [字段定义](../../DATASET.md)*
