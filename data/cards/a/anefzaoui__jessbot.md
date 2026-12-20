# anefzaoui/jessbot

⭐ 5 · JavaScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/anefzaoui/jessbot) · [官网](https://anefzaoui.github.io/jessbot/) · 个人维护

**家庭自托管 AI 助手：后台持续干活，外发消费须人工批准**

自托管的多人家庭 AI agent：每个成员有私人聊天，agent 内置无头浏览器可查网页、比价、填写搜索，并在后台持续执行提醒跟进、定时检查、晨间摘要与分步目标。产物汇集到 Library（Office 文件、PDF、音频等）。安全机制以代码决定权限：外发/消费/预订动作停在批准卡片，设周消费限额、网络隔离围栏、无 shell 执行、密钥封装与活动日志。安装需终端操作，支持 Docker 与 Node.js 两种方式，默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 批准卡片机制：外发邮件、购物、预订等动作先展示确切文本，批准后才执行
- 内置无头浏览器（Patchright/Playwright），后台任务在重启后可恢复且不重复发送
- 多人设置：按人/组配置可用工具、行为与周消费限额，记忆按人私有
- 不可信内容围栏：网页/邮件/文件注入模式标记，隐藏文本剪除

## 适用场景

- 让助手在后台盯机票/票价变化，降价时通知我
- 家里共用一个助手：购物清单、生日提醒、闹钟与晨间摘要
- 让 AI 代写邮件或填表，发送前我逐条审批
- 不想数据出本机，只在局域网或 VPN 内使用助手

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A self-hosted AI agent for your household.
> L25: You bring the AI model: Jessbot talks to OpenRouter by default, or to any OpenAI-compatible
> L131: The agent is useful because it can act, so what it may do is decided in code, not only in its instructions:

## 星数曲线

```mermaid
xychart-beta
    title "anefzaoui/jessbot 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6a652e673d55` · [字段定义](../../DATASET.md)*
