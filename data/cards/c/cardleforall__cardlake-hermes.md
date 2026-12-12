# cardleforall/cardlake-hermes

⭐ 4 · Python · AGPL-3.0 · 推送 2026-11-10 · [GitHub](https://github.com/cardleforall/cardlake-hermes) · [官网](https://cardlake.app) · 组织维护

**Cardlake 用户的 Telegram 待办卡片插件：在 Hermes 中收发与勾办**

Hermes Agent 的插件，把 Cardlake 的每日卡片流（提醒、待学、链接、工作等）送进用户的 Telegram 私聊：每张卡片带 Done、Tomorrow、Undo 按钮，早晨定时推送到期清单并置顶勾办列表；转发链接、语音即可存为卡片，由 Hermes 已使用的模型判定卡片类别。需 Hermes 0.22.5+ 与 Cardlake 账号，可连 cardlake.app 或自托管副本；通过 Hermes 插件目录或 GitHub 安装，AGPL-3.0 许可。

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

- Telegram 卡片按钮（Done/Tomorrow/Undo）与置顶到期清单
- 转发链接或语音即存为卡片，模型判定类别并过滤敏感字符串
- 早晨消息由插件排版而非模型生成，样式固定且只读不改卡片
- 支持自托管 Cardlake 副本，自动读取连接地址

## 适用场景

- 在 Telegram 里每天早晨收到到期提醒清单并逐项勾办
- 刷到文章视频时转发给 Hermes 稍后阅读
- 自托管 Cardlake 时把卡片流接入聊天机器人

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Cardlake keeps what you mean to get back to (reminders, articles and videos to learn from, links, work) in one daily
> L65: |`/cardlake save <text>`|Saves your text as a card; your model picks the kind|

## 星数曲线

```mermaid
xychart-beta
    title "cardleforall/cardlake-hermes 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `fdc87904ab14` · [字段定义](../../DATASET.md)*
