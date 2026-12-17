# openwaka/openwaka

⭐ 144 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/openwaka/openwaka) · [官网](https://go.openwaka.com/github) · 组织维护 · 中文 README

**自托管的团队 AI 员工：在 Slack/WhatsApp/Telegram 里接活干活**

以'AI 员工'形态部署的团队应用：团队共享一份技能、文档与已连接应用，成员各自私聊 Waka 并把结果带回原对话；支持定时任务、文件与沙箱脚本、团队/个人记忆，发送与删除等破坏性操作需成员审批。通过 OpenConnector 提供 1,700+ 应用集成、AIsa 提供 6,000+ 外部数据 API。生产环境仅支持 Vercel 部署，本地可用 Docker Compose 试用；自托管需 OOMOL 与 AIsa 的 API key，多团队托管需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 团队共享技能与集成、成员对话私有的双层结构
- 发送/删除/付费等不可逆操作需聊天内成员审批
- 通过 OpenConnector 连接 1,700+ 应用，接入 6,000+ 外部数据 API
- 模型经 Vercel AI Gateway 配置（WAKA_MODEL）

## 适用场景

- 在 Slack 里让 AI 员工生成每周销售与支出报告
- 客服回复前核对订单、退款政策与历史对话
- 把签约提案转成带负责人和截止日期的交付计划

## 场景标签

`聊天机器人` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hi, I’m Waka, your team’s AI employee. Hire me where your team works and connect your apps.
> L99: - **Models** — Any model on Vercel AI Gateway, set with `WAKA_MODEL`. The default is Claude Sonnet 5.5.
> L122: App integrations are powered by OpenConnector, the open source connector gateway from OOMOL. OpenWaka uses OOMOL's

## 星数曲线

```mermaid
xychart-beta
    title "openwaka/openwaka 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 71 --> 150
    line [77, 144]
```

2026-12-16 77 → 2026-12-17 144（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c2d2366bfd7c` · [字段定义](../../DATASET.md)*
