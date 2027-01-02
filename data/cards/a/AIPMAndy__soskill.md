# AIPMAndy/soskill

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AIPMAndy/soskill) · 个人维护 · 中文 README

**面向 AI Agent 用户的 OpenClaw Skill 搜索聚合工具**

一个开源 Skill 搜索与聚合工具：从 GitHub/ClawHub 抓取 Skill 元数据，聚合 2700+ 开源 Skill，通过关键词匹配加多维度评分进行推荐排序，返回 Top-K 结果及安装命令。带安全过滤机制自动剔除高风险 Skill。使用方式为 Python CLI 脚本，支持中文/英文查询、可调匹配阈值、JSON 输出用于脚本集成，另提供本地 Streamlit Web UI（标注即将上线）。面向需要查找和安装 agent Skill 的开发者与用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 2700+ 开源 Skill 并返回 Top-K 匹配结果
- 自动过滤高风险 Skill 的安全机制
- CLI 支持 JSON 输出便于脚本集成
- 抓取来源为 GitHub/ClawHub 的 Skill 元数据

## 适用场景

- 输入中文需求描述查找对应的 Skill
- 安装前筛除危险命令/提示注入等高风险 Skill
- 脚本中通过 JSON 输出集成 Skill 推荐
- 本地运行 Web UI 浏览和搜索 Skill

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L108: 1. **数据聚合**：从 GitHub/ClawHub 抓取 Skill 元数据
> L109: 2. **智能匹配**：基于关键词匹配 + 多维度评分
> L47: |🔒 **安全**|自动过滤高风险 Skill|

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/soskill 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bf51db5f76a2` · [字段定义](../../DATASET.md)*
