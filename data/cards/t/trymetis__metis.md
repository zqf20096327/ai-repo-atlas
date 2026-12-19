# trymetis/metis

⭐ 31 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/trymetis/metis) · [官网](https://www.trymetis.email) · 组织维护

**自托管邮件/日历/网盘/联系人客户端，带自选模型 AI 助手**

开源的邮件、日历、网盘与联系人客户端，聚合用户已有的 Gmail、Outlook、Zoho、IMAP、CalDAV、CardDAV 等账户到一个应用。提供统一收件箱、跨账户搜索、画布式工作流自动化、MCP 接入，以及可自带模型的 AI 助手（发送/删除前需确认）。通过 metis CLI 在自有 Linux 服务器上以 Docker 容器运行，更新失败可自动回滚，实例可加密导出；亦提供官方托管版 Metis Cloud。采用 AGPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账户合并收件箱，覆盖 Gmail/Outlook/Zoho/IMAP/CalDAV/CardDAV
- 自带模型 AI 助手，支持 OpenAI、Anthropic 及任何 OpenAI 兼容 API
- 画布式工作流自动化与 MCP 客户端接入（Claude、Cursor、VS Code）
- metis CLI 一条命令安装，Docker 容器运行，实例可加密导出

## 适用场景

- 把多个邮件/日历/网盘账户聚合到自托管的一个应用中
- 关闭或自定义 AI 模型，仅在自己开启时使用邮件助手
- 通过 MCP 从 Claude、Cursor 等客户端操作邮件与日历

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: Metis Suite is an open-source mail, calendar, drive and contacts client. It connects to the accounts you already ha
> L23: - **AI on your terms.** Bring your own model from OpenAI, Anthropic, or anything with an OpenAI-compatible API, inc
> L55: - **Workflows.** Build automations on a canvas that start on new mail, calendar events, drive changes, schedules or

## 星数曲线

```mermaid
xychart-beta
    title "trymetis/metis 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 20 --> 37
    line [21, 22, 23, 24, 34, 35, 36, 34, 31, 31]
```

2026-11-20 21 → 2026-12-19 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c397f0492a75` · [字段定义](../../DATASET.md)*
