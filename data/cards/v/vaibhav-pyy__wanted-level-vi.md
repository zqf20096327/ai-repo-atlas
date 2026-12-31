# vaibhav-pyy/wanted-level-vi

⭐ 17 · JavaScript · 推送 2026-12-27 · [GitHub](https://github.com/vaibhav-pyy/wanted-level-vi) · 组织维护

**为高校科技活动提供的现场活动平台：报名、计分、AI 互动与 QR 竞速**

由 Evolve.AI 社团为一次校园技术活动开发并实际运行的平台，覆盖三个环节：五项线下小游戏的第一轮、AI 角色创作与 AI 评分的第二轮、LLM 越狱式对话与校园 QR 寻宝的决赛。含移动端队伍应用与管理端控制室，支持 SOTA 排行、SSE 实时更新、多 LLM 服务商链与离线 mock 兜底。基于 Node.js 22 + Express + 内置 SQLite，无构建步骤，单机通过 Cloudflare tunnel 对外服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 联系人对话游戏：队伍需说服 LLM 释放下一个地点，服务器强制信号一次性释放
- 温度 0 的第二 LLM 裁判校验任务完成，且泄露系统提示词无收益
- LLM 提供商链（主+最多 4 备份）与健康跟踪，全部失败时离线 mock 兜底
- 仅 4 个运行时依赖、无原生模块，npm start 即可运行并自动种子演示数据

## 适用场景

- 举办需要报名、配对计分与实时排行榜的校园竞赛
- 组织以 LLM 越狱为主题的互动游戏环节
- 用任意图片 AI 生成角色并由 AI 评分的创作比赛
- 单台笔记本通过 Cloudflare tunnel 承载全场手机接入的现场活动

## 场景标签

 · 领域:活动/教育娱乐平台

## 证据(README 行号)

> L15: **WANTED LEVEL VI** was a GTA-themed technical event run by **Evolve.AI**, the club of the Department of AI & ML at
> L40: |**`/play`** Crew app|participants|A mobile-first, GTA-style mission phone: briefing, round tabs, live standings, a
> L105:  - Node.js 22 with Express 4. The database is Node's built-in `node:sqlite`, so there are no native modules and it

## 星数曲线

```mermaid
xychart-beta
    title "vaibhav-pyy/wanted-level-vi 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `88f60d75dd67` · [字段定义](../../DATASET.md)*
