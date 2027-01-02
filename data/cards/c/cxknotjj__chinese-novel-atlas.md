# cxknotjj/chinese-novel-atlas

⭐ 17 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cxknotjj/chinese-novel-atlas) · [官网](https://deerfect.me/chinese-novel-atlas/demo/) · 个人维护 · 中文 README

**把长篇网文拆成可按阅读进度截断、不剧透的小说设定地图集**

一个面向小说分析的 Agent Skill（含六条流程：analyze/ask/compare/export/map/audit），把完本长篇网文经分批抽取、合并校验后编译成统一的 atlas 档案，再投影为九个视图：人物图谱、设定百科、地点志、世界地图、势力版图、节奏曲线、境界轨迹、伏笔台账。每条结论带 chN:pM 原文坐标；支持按 cutoff_ch 按阅读进度截断内容，未来章节默认锁定，validate.py 会拦截剧透式描述。提供在线 Demo；抽取由执行 Agent 完成，本产品不调用外部模型 API、不启动服务。安装包不带示例小说。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个视图共用一份 atlas 档案，实体/关系/伏笔均带原文坐标
- 按阅读进度 cutoff_ch 截断全部视图，validate.py 拦截剧透式文本
- 伏笔台账按「多久没被再提」区分已回收/超期，而非按埋设时长
- 支持 .txt（utf-8/GBK/Big5）/ .md / .epub 输入，长书可多子 Agent 并行抽取

## 适用场景

- 边读网文边查人物、地点、伏笔，不被未读章节剧透
- 对完本小说做设定问答并核对原文出处
- 对比两本书的伏笔回收率、节奏与势力结构
- 导出单页设定集、角色表或多层小说地图

## 场景标签

`知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L35: - **核心是 1 个 Agent Skill，内含 6 条流程。** 分析、问答、对比、导出、地图、疑点复核都能被 Agent 直接调用；`index.html` 只是同一份数据的发布面。
> L113: 把 `skills/novel-atlas/` 挂到 Agent 的 skill root（或让 Agent 直接读它的 `SKILL.md`）即可；不需要启动服务，也不调用外部模型 API。
> L106: |`analyze`|“分析《我的书》完本”|分章、批次抽取、合并、校验、快照|`atlas/`、`index.html`|

## 星数曲线

```mermaid
xychart-beta
    title "cxknotjj/chinese-novel-atlas 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 16
    line [3, 4, 6, 7, 8, 13, 15, 15]
```

2026-12-07 3 → 2027-01-02 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b96a9d224773` · [字段定义](../../DATASET.md)*
