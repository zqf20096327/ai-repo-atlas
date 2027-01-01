# Harmix/open-stanley

⭐ 12 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Harmix/open-stanley) · [官网](https://harmix.github.io/open-stanley/) · 组织维护

**为创始人/运营者从会议笔记生成 LinkedIn/X 帖子的 Claude 插件**

以 Claude 插件（含 17 个 skills 与 critic/fact-checker/scout 子代理）形式运行：通过已连接的 MCP 读取会议、Slack、邮件、文档等素材，将素材改写为用户声音的 LinkedIn 与 X 帖子，每条声明附来源 receipt，发布前经 AI 痕迹与平台规则审计，通过用户已登录浏览器发布与评论，并以定时任务运行日常流程、从用户修改中归纳规则。支持 Cowork、Claude Code 及读取 SKILL.md 的 agent。免费开源（MIT），需已有的 Claude 订阅计划；面向有真实工作内容但缺少发帖时间的创始人、运营者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从用户自有素材改写生成，禁止从话题凭空生成声明，每条声明带来源 receipt
- 17 个 skills 覆盖 mining/writing/audit/scout/publish/rituals 等环节，含 fact-checker 子代理
- 通过用户已登录浏览器发布，不需要 LinkedIn API key
- 存储用户每次草稿→终稿 diff，重复出现后升级为可读规则

## 适用场景

- 把本周会议和 Slack 讨论整理成 LinkedIn/X 帖子
- 发布前检测草稿的 AI 痕迹并核对声明来源
- 用自己账号的数据做帖子实验并跟踪效果
- 用定时任务自动执行每日发帖流程

## 场景标签

`AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open head of content for the agent you already pay for. A free, open-source alternative to Stanley (getstanley.ai
> L9: It mines your own meetings, Slack, email, docs, and notes through whatever MCPs you have connected, drafts LinkedIn 
> L47: **Does it work with Claude Cowork?** Yes, that is where it was built and where the first account runs it; also Clau

## 星数曲线

```mermaid
xychart-beta
    title "Harmix/open-stanley 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-19 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f9f629b41f84` · [字段定义](../../DATASET.md)*
