# modelplan/modelplan

⭐ 42 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 组织维护 · 中文 README

**macOS 菜单栏 AI 编码配额仪表盘：查看余量、重置与模型档位建议**

ModelPlan 提供 macOS 菜单栏应用（beta）、网站、CLI、Skill 及 Claude Code/Codex 插件，聚合各编码订阅的 5 小时与每周配额窗口、重置时间与官方重置公告，并基于公共基准、官方价格与任务耗时给出模型与 effort 选择建议。数据通过定时构建、内容哈希校验的发布物分发；个人配额与使用记录仅在本地读取和保存，匿名无遥测，且只建议不代为切换模型。要求 Apple silicon 与 macOS 15+，beta 为 ad-hoc 签名未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 菜单栏配额小部件：余量、重置时间与会话活动
- 按能力/成本/耗时对比模型各档 effort 并标出 ★ 推荐
- Claude Code 与 Codex 插件及通用 Skill 集成
- 只读开放 API（无 key、OpenAPI、llms.txt、ICS 日历）

## 适用场景

- 管理多个 AI 编码订阅的配额消耗与重置计划
- 为任务挑选模型与 effort 档位以权衡成本与耗时
- 在编码会话中通过 Skill/插件获取配额提示

## 场景标签

 · 领域:开发者工具/配额与用量管理

## 证据(README 行号)

> L4: See your remaining quota, reset times and model efforts on your Mac, and decide what to run next using checkable pub
> L45: The Claude Code and Codex plugins bring ModelPlan into your coding sessions. They bundle the Skill and CLI for auto
> L106: Public benchmarks, vendor pages, plan rules and news feed a verified, content-hashed publication. The Mac app, web

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-26 41 → 2026-12-25 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a5082ebac81d` · [字段定义](../../DATASET.md)*
