# nexsjournal/AISummary-longSVG

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nexsjournal/AISummary-longSVG) · 组织维护 · 中文 README

**把 AI Agent 年度项目记录生成微信公众号动态 SVG 年报的 Skill**

一套 Agent 中立的开源 Skill（Python 实现，仅需 Python 3.10+，渲染只用标准库）：先确定总结对象 Agent 与年份，读取用户授权的会话导出、项目清单或工作区记录，聚合为统一事实快照（schema_version 2），再一次性渲染 8 套原创视觉模板，输出公众号自动增长版、单屏循环版、手动滚动、定时叙事与静态版 SVG/HTML，并附带 SVG 校验器。面向使用 WorkBuddy、DeepSeek、Trae、豆包、通义千问、Codex 或 Claude Code 的用户。内置隐私策略（hide/mask/only_show）与敏感信息自动清除。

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

- 一次渲染 8 套视觉模板并生成推荐发布版
- 公众号自动增长版：约 60 秒逐屏长高至 11 屏，不依赖外部 JavaScript
- 隐私策略 hide/mask/only_show，默认清除邮箱、手机号、密钥与长令牌
- 附 SVG 校验器，检查禁用标签、动画属性、尺寸与体积

## 适用场景

- 把一年在某个 AI Agent 上的项目记录做成公众号年度总结长图
- 客户项目需脱敏时按别名和区间展示后发布
- 不同 AI 平台间复用同一套年报生成流程

## 场景标签

 · 领域:内容生成/数据可视化

## 证据(README 行号)

> L11: AI Summary SVG（`ai-summary-svg`）是一套 Agent 中立的开源 Skill。它先确定你要总结的 Agent 与年份，再把会话导出、项目清单或工作区记录聚合成统一事实快照，最后生成 8 套原创视觉系统
> L13: 它不绑定 Codex。WorkBuddy、DeepSeek、Tree/Trae、豆包、通义千问、Codex、Claude Code 等平台都可以使用同一套 Skill；真正的限制只有平台能否读取用户授权的数据并执行本仓库脚本。
> L113: 5. 渲染 8 套模板，并为每套自动生成公众号自动增长版、单屏循环版、手动滚动版、定时叙事版与静态版。

## 星数曲线

```mermaid
xychart-beta
    title "nexsjournal/AISummary-longSVG 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1c8b5811d9c6` · [字段定义](../../DATASET.md)*
