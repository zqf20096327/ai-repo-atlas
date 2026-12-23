# hirecarl/carl

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/hirecarl/carl) · [官网](https://hirecarl.com) · 个人维护

**驻留 Slack 的开源 AI 员工，接工具执行任务**

Carl 是部署在 Slack 中的 AI 员工应用：在会话中 @Carl 提问、总结对话或交付任务（修 bug 开 PR、Linear 周报、定时提醒、笔记转行动项、联网调研生成 CSV 表格）。支持自托管到 Cloudflare（使用自己的模型 API key，无 token 转售），也提供 hirecarl.com 托管版（按成本加 20% 计费）。集成走 MCP 连接（Linear、Tavily、Notion、GitHub 等，只读请求），编码功能需 Workers Paid 与 GitHub App 附加项。README 将其定位为 Viktor 的开源替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Slack 线程内问答、总结、定时与循环任务
- 修 bug 工作流：新建分支改代码并开 pull request
- MCP 连接 Linear/Notion/GitHub/Tavily 等只读集成
- 自托管到 Cloudflare，自带 AI key，按用量付费

## 适用场景

- 在 Slack 里让 AI 修复 issue 并自动提交 PR
- 每周定时生成 Linear 进展汇总到频道
- 把会议笔记转成带负责人和截止日期的行动项
- 联网调研并输出带来源的 CSV 表格

## 场景标签

`工作流自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An AI employee that lives in your Slack.
> L17: Mention `@Carl` in a Slack thread to ask a question, catch up on a conversation, or hand off real work. Carl replie
> L38: |Integrations|MCP connections, such as Linear and Tavily|9,800+ tools, per viktor.com|

## 星数曲线

```mermaid
xychart-beta
    title "hirecarl/carl 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 13
    line [3, 4, 6, 7, 8, 10, 12, 12]
```

2026-12-13 3 → 2026-12-23 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8467e416b73b` · [字段定义](../../DATASET.md)*
