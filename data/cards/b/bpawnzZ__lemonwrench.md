# bpawnzZ/lemonwrench

⭐ 20 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/bpawnzZ/lemonwrench) · 个人维护

**面向 AI 编码 Agent 的汽修手册查询技能：输出工序、扭矩表与图注**

一个 SKILL.md 格式的 Agent 技能，配套一个仅用标准库的 Python 导航脚本（lemon.py），从免费的 OEM 维修手册站点（lemon-manuals.la）索引并查询约 10,000 辆美加车型（1960–2025，69 个品牌）的维修信息。核心机制：一次性索引车型的链接树并缓存到本地，查询转为本地 grep，只抓取命中的页面；带镜像链故障转移、Internet Archive 回退与三级来源（手册→零件目录→技师共识）置信标注。无 API key、无浏览器依赖，Python 3.9+ 可独立运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 69 个品牌、1960–2025 约 10,000 车型，含已停产品牌与 EV
- 链接树一次性索引 + 本地 grep，缓存 7 天可配置
- 三来源规则输出置信列，区分手册原文与技师共识
- pic/note 子命令下载图注并永久存为文本描述

## 适用场景

- 让 Claude Code/Hermes 等技能型 Agent 直接查询某车型维修步骤与扭矩规格
- 自己动手修车时按脚本独立查询工序和紧固件扭矩
- 为整车厂车型生成带扭矩表与标注图件的维修笔记

## 场景标签

 · 领域:汽车维修/知识检索

## 证据(README 行号)

> L3: **A skill for AI coding agents — Claude Code, Hermes, or any harness that reads `SKILL.md`** — that turns a car into
> L53: |`scripts/lemon.py`|Stdlib-only navigator — indexes a vehicle's link tree once, then answers from a local grep|
> L74: Stdlib only, **Python 3.9+**. No API key, no browser, no dependencies. Cache lives in `~/.cache/lemon/`, so the sec

## 星数曲线

```mermaid
xychart-beta
    title "bpawnzZ/lemonwrench 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-01"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-12-03 21 → 2027-01-01 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee53af9cc56a` · [字段定义](../../DATASET.md)*
