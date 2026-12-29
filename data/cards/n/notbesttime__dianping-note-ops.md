# notbesttime/dianping-note-ops

⭐ 4 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/notbesttime/dianping-note-ops) · 个人维护 · 中文 README

**个人创作者的大众点评探店笔记自动化流水线**

把探店笔记生产拆为七环节的技能仓库：选店、抓取门店真实数据（评分/人均/招牌菜）、从小红书采集实拍图、用 Pillow/PowerShell/Node 三种后端生成封面与拼图并做感知哈希查重、生成带禁词与标签校验的四段式文案、给出发布入口指引；另含 published.json 多 agent 防撞店台账、每日定时自动化提示词与能力探针脚本（全流程/半自动/纯文案三档）。支持 Claude Code、Cursor、豆包等能跑 Python 并读写本地文件的 agent。脚本不代发，发布由用户完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 能力探针脚本将环境分为全流程/半自动/纯文案三档
- 出图提供 python-pillow / powershell / node 三后端，结果与查重哈希一致
- 小红书采图与一张源图只用一次的去重校验
- published.json 多 agent 共享台账防止重复写店

## 适用场景

- 每天自动生成一篇探店笔记的图文和文案供我发布
- 为大众点评创作分成活动批量做合规探店内容
- 把这套流程装进 Claude Code 或豆包等 agent 里跟着做

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: 把「今天发哪家店、图从哪来、文案怎么写、从哪个入口发」压成一条能每天自动跑的生产线。
> L110: > 本仓库是**agent 无关**的——任何能跑 Python、能读写文件的 agent 都能用。
> L164: **发布仍由用户本人点**——脚本不做代发、不模拟点击、不碰虚拟定位。

## 星数曲线

```mermaid
xychart-beta
    title "notbesttime/dianping-note-ops 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `adef89c2febc` · [字段定义](../../DATASET.md)*
