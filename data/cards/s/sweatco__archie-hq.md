# sweatco/archie-hq

⭐ 19 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/sweatco/archie-hq) · 组织维护

**在 Slack 中委派任务给 Claude 驱动的 AI 员工**

Archie 是一个运行在 Slack/CLI/GitHub 之上的 AI 员工系统：用户在 Slack 中委派任务，一个 PM agent 加载领域技能并将大块工作委派给它生成的 worker，最后以单一声音汇报。基于 Claude Agent SDK 构建，通过插件目录添加技能/worker/钩子，无需改核心代码；任务运行在 bubblewrap/sandbox-exec 沙箱内，文件系统与网络受白名单限制，代码变更与关键 MCP 调用需人工审批。无数据库与消息队列，状态存于磁盘与 git。需 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 PM agent 架构，通过 SDK 的 Agent 工具生成后台 worker 并回收报告
- 插件化扩展：技能、worker 类型、钩子按 Claude Code 插件结构加载
- OS 级沙箱（bubblewrap/sandbox-exec）+ 网络白名单 + 人工审批门
- 无数据库/消息队列，文件式会话存储与崩溃恢复

## 适用场景

- 在 Slack 中像同事一样委派工程、营销、分析、运营任务
- 代码任务自动开分支、提交并创建 PR，经人工审批后合并
- 通过投放插件目录为团队接入新领域技能
- 接入 Jira/Firebase/BigQuery 等 MCP 工具并按审批层级管控

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Archie is an AI employee** — you delegate real work to it in Slack, the same way you would to a colleague, and it 
> L9: Under the hood a task is one long-lived agent — the PM — that loads the skill for the domain, hands bulky or special
> L167: - **AI:** Claude Agent SDK

## 星数曲线

```mermaid
xychart-beta
    title "sweatco/archie-hq 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ede690e5aea8` · [字段定义](../../DATASET.md)*
