# Xnurta/Xnurta-MCP

⭐ 14 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Xnurta/Xnurta-MCP) · 组织维护

**将亚马逊广告数据接入 AI 助手的 MCP 服务器**

Xnurta MCP 通过 MCP 协议把亚马逊广告数据与操作能力接入 AI 助手：支持自然语言查询绩效数据、AI 托管组管理、SP/SB/SD 广告活动与广告组创建、预算与竞价策略编辑、关键词与否定定向管理，以及 Amazon DSP 只读查询。授权后免重复登录。采用 MCP Tools + Skills 两层结构：Tools 提供数据访问，Skills 分必需（8 个）与可选（15 个）按工具家族安装。删除广告活动不支持，仅支持通过状态更新归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言查询广告绩效（ACOS/ROAS/TACOS 等）并生成周报、月报模板
- SP/SB/SD 广告活动与广告组的创建与在线编辑，写入前需两阶段确认
- Amazon DSP 只读查询，与 Sponsored Ads 数据分开呈现
- 搜索词诊断：基于可复现规则分类搜索词并识别浪费花费与否定/拓展候选

## 适用场景

- 在 AI 助手中直接询问上周广告活动 ACOS 排名或 TACOS 趋势
- 结合自己的成本与毛利数据计算真实盈亏
- 把高频分析问题固化为模板并定时生成周报
- 创建、编辑和管理 AI 托管组与广告活动

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Bring Xnurta's advertising capabilities into your own AI agent (Claude, ChatGPT, and more) and make your data part o
> L33: Xnurta MCP works with any MCP-compatible AI assistant. Recommended and fully tested:
> L44: 1. **Choose an authorization method and connect MCP** — Xnurta MCP supports both OAuth and MCP Token; choose based 

## 星数曲线

```mermaid
xychart-beta
    title "Xnurta/Xnurta-MCP 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2a37f78d179f` · [字段定义](../../DATASET.md)*
