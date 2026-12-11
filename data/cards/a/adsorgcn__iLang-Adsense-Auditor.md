# adsorgcn/iLang-Adsense-Auditor

⭐ 34 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/adsorgcn/iLang-Adsense-Auditor) · 组织维护 · 中文 README

**AdSense 过审前置审核技能包：对照 Google 政策逐条查网站**

以 agent skill（SKILL.md）形式分发的网站审核工具：安装到支持读写文件的 AI 工具（Claude 网页版/手机 App、Claude Code、Codex、OpenClaw、腾讯 WorkBuddy、飞书智能伙伴、Hermes）后，用一句话触发审核——抓取网站，对照 Google 官方发布商政策的 29 条要求逐条检查，跑完整性自检，输出两层报告：人话结论（能否申请/卡在哪/修复顺序）与逐条明细（要求、证据、官方依据、精确到文件与行的改法）。核心机制为判断向量输出与代码强制的完整性闸门（漏检即报错），技术设计写在 ARCHITECTURE.md。README 明确声明不保证过审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对照 Google 官方 29 条政策逐条检查，输出判断向量而非单一标签
- 完整性由代码强制，漏检即报错
- 七种 AI 工具各配一份安装教程，部分平台支持审核后代为修改
- 报告按修复性价比排序并给出精确到文件行的改法

## 适用场景

- 申请 AdSense 前把会被拒的问题全部查出来
- 被拒后拿到「问题多严重、先改哪个」的可执行清单
- 让能读写文件的 AI 工具审完直接代为修复

## 场景标签

 · 领域:网站审核/Webmaster 工具

## 证据(README 行号)

> L13: 这个工具是一个「skill」(技能包)。你不需要懂什么是 skill——找到你正在用的那款 AI,点进对应的教程,照着做就行。每份教程第一句就告诉你「需要先准备什么」。
> L31: 它会抓取你的网站、把 Google 的 29 条要求逐条检查一遍、跑一遍完整性自检,然后给你报告。如果你还想让它顺手改,直接说「帮我改好」。

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/iLang-Adsense-Auditor 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-12 34 → 2026-12-11 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-26 · 置信度 high · 依据 README sha `82cb36e79068` · [字段定义](../../DATASET.md)*
