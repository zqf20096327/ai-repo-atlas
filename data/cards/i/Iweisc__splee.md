# Iweisc/splee

⭐ 29 · Rust · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/Iweisc/splee) · 个人维护

**自托管开源 AI SDR：找线索、写冷邮件、回复意向**

Splee 是自托管的开源 AI 外呼代理（AI SDR）与冷邮件平台，建模于 explee.com。用户粘贴自己的网站后，Claude agent 研究公司、竞争对手与买家细分，在网络上检索匹配公司及决策者，逐人撰写个性化冷邮件并从用户自己的邮箱按每日限额发送；同时通过 IMAP 读取回复，对有意向的线索起草带预约链接的答复。支持邮箱轮换与预热、A/B 测试、多语言撰写、MCP 服务器接入 Claude/ChatGPT、Autopilot 自动补货与 Plays 规则引擎。运行在用户自己的机器或服务器上，数据不经第三方外呼平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude agent 检索公司/决策者、撰写个性化冷邮件并按每日限额从自有邮箱发送
- IMAP 轮询回复并分类（意向/提问/不感兴趣等），自动起草带预约链接的答复
- MCP 服务器支持从 Claude、ChatGPT、Claude Code、Cursor 中操作搜索与活动
- 邮箱轮换、预热、跟进串接、A/B 测试（至多四个角度）与统一收件箱

## 适用场景

- 粘贴网站后自动找到买家并批量发送个性化冷邮件
- 自托管替代托管式外呼平台，邮件从自己邮箱发出
- 从 Claude/ChatGPT 聊天中搜索公司、启动活动并批准邮件草稿
- 监控网站访客公司并自动加入外呼活动

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L17: Splee is a free, open-source AI SDR (an AI outbound agent) that you host yourself, modelled on explee.com. You past
> L31: **Does it work from Claude, ChatGPT, Claude Code or Cursor?** Yes. Splee's MCP server lets you search companies, st

## 星数曲线

```mermaid
xychart-beta
    title "Iweisc/splee 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 31
    line [5, 6, 7, 8, 11, 12, 13, 15, 18, 20, 21, 22, 23, 24, 25, 26, 29, 29]
```

2026-11-20 5 → 2026-12-19 29（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `229fba28007f` · [字段定义](../../DATASET.md)*
