# Xquik-dev/tweetclaw

⭐ 97 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Xquik-dev/tweetclaw) · [官网](https://docs.xquik.com/guides/tweetclaw) · 组织维护

**给 OpenClaw agent 加 X/Twitter 搜索、导粉与发帖能力的插件**

TweetClaw 是 OpenClaw 平台的 X (Twitter) 插件，让 agent 通过自然语言完成推文搜索、时间线读取、粉丝/关注列表导出、关键词监控与发帖回复等操作。后端调用 Xquik 的第三方 REST API，无需 X 官方开发者账号；计费走 Xquik 预付额度或 MPP 机器支付。安全机制上采用双层控制：tweetclaw 工具默认关闭需显式加入 allow 列表，且写操作、私密读取与付费调用均触发逐次审批提示。通过 openclaw plugins install 或 Skills.sh 的 SKILL.md 安装，MIT 许可。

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

- 通过 openclaw plugins install 安装的 OpenClaw 插件，支持 SKILL.md 技能分发
- explore 免费本地目录检索 + tweetclaw 结构化调用，共覆盖 192 个 API 操作
- 写操作、私密读取与付费调用触发逐次审批提示
- 支持预付额度与 MPP（Machine Payments Protocol）两种付费方式

## 适用场景

- 让 agent 自动回复感谢帖或定时发布推文
- 搜索并导出某账号的粉丝列表做抽奖活动
- 监控指定账号或关键词的新推文/回复事件
- 查询 X 趋势话题与情感分析

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # TweetClaw, the OpenClaw X (Twitter) Bot Plugin
> L16: openclaw plugins install clawhub:@xquik/tweetclaw
> L121: TweetClaw is an OpenClaw plugin, not an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/tweetclaw 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-10", "2026-11-21", "2026-11-29"]
    y-axis "stars" 93 --> 98
    line [95, 94, 95, 96, 95, 96, 97, 97]
```

2026-10-27 95 → 2026-11-29 97（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7e56f75615c5` · [字段定义](../../DATASET.md)*
