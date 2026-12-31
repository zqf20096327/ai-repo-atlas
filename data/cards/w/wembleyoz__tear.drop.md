# wembleyoz/tear.drop

⭐ 9 · TypeScript · 推送 2026-12-27 · [GitHub](https://github.com/wembleyoz/tear.drop) · [官网](https://teardrop.in) · 个人维护

**与 AI「见证者」对话的74张牌沉思应用**

Web 沉思应用：用户与基于 Claude 的「见证者」agent 对话，agent 不评判不建议，一次只问一个问题，可在用户认出真相时暂停；用户以自己的句子记录为「泪滴」，并关联当时的卡牌。技术栈为 Next.js/TypeScript、Postgres（Neon）、Vercel 部署，agent 定义在私有仓库。隐私为架构约束：内容 AES-256-GCM 加密、无账号对话 7 天删除、日志不含内容、多层成本限额。面向想自我觉察的终端用户，本地运行用 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Managed Agents 驱动的单问题式「见证者」对话与状态机防护（tear-guard）
- 卡组以数据形式提供，其他助手（如 Grok）可据纯文本卡组自行主持对话
- 隐私架构：AES-256-GCM 加密、无内容日志、7 天无账号对话删除、GDPR 数据导出/删除
- 版本化同意、HMAC 会话令牌、BotID 与会话/时/日多层预算限制

## 适用场景

- 通过一次一张卡牌的引导式对话做自我沉思
- 无账号、零门槛直接开始对话，需要时再注册保存记录
- 以 PWA 形式在手机上安装使用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Teardrop pomaga człowiekowi zobaczyć coś prawdziwego o sobie, zamiast mu to mówić. Świadek (agent na Claude) nie oc
> L13: To repozytorium zawiera aplikację webową: Next.js na Vercelu, Postgres na Neon i agenta w Claude Managed Agents. De

## 星数曲线

```mermaid
xychart-beta
    title "wembleyoz/tear.drop 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 15
    line [6, 10, 13, 14, 13, 11, 10, 9, 9]
```

2026-12-16 6 → 2026-12-31 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `11b763eaf1df` · [字段定义](../../DATASET.md)*
