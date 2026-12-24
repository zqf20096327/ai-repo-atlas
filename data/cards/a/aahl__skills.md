# aahl/skills

⭐ 165 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aahl/skills) · [官网](https://skills.sh/aahl/skills) · 个人维护 · 中文 README

**面向智能体的多场景技能集合（智能家居/TTS/搜索/比价等）**

以 SKILL.md 形式组织的 agent 技能集合，通过 npx skills add 安装。包含约 16 个技能，覆盖：MCP 协议控制 Home Assistant 及配置生成、Edge TTS/GLM-TTS 文本转语音、Qwen ASR 音频转写、DuckDuckGo 搜索、DeepWiki 文档检索、飞书/Lark OpenAPI 管理、EdgeOne 部署、Google Trends、加密货币行情、中国天气预报、国家统计局数据查询、剪映剪辑、影视搜索播放、全网商品比价。部分技能标注无需 API key。面向 Claude 类 agent 框架用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个左右的 agent 技能，覆盖智能家居、TTS/ASR、搜索、数据查询等
- 基于 MCP 协议的 Home Assistant 控制与配置构建技能
- 多个技能无需配置或 API key（Qwen ASR、EdgeOne）
- 针对中国场景的技能：天气预报、国家统计局数据、全网比价

## 适用场景

- 让 agent 控制和管理 Home Assistant 智能家居
- 给 agent 添加网页搜索、文档检索能力
- 查询中国经济/人口/房价等公开统计数据
- 让 agent 追剧追番或比价购物

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L1: # AAHL's Agent Skills
> L3: ## 📥 Install Skills
> L6: npx skills add aahl/skills

## 星数曲线

```mermaid
xychart-beta
    title "aahl/skills 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-15", "2026-12-24"]
    y-axis "stars" 164 --> 167
    line [165, 166, 165, 165]
```

2026-11-25 165 → 2026-12-24 165（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ac756b807b7` · [字段定义](../../DATASET.md)*
