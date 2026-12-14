# supadata-ai/skills

⭐ 10 · Shell · MIT · 推送 2026-11-03 · [GitHub](https://github.com/supadata-ai/skills) · [官网](https://supadata.ai) · 组织维护

**教 AI Agent 使用 Supadata API 抓取转录/元数据/网页的技能包**

遵循 Agent Skills 规范的技能包：通过 SKILL.md 入口加 references/ 渐进式披露文档，教会 Agent 调用 Supadata API 获取 YouTube/TikTok 等平台视频转录字幕、社交媒体元数据、网页转 Markdown 抓取、整站爬取、URL 映射，以及按 prompt 或 JSON Schema 从视频抽取结构化 JSON。用 npx skills 命令安装，支持为 claude-code/cursor/codex 等 60+ Agent 指定安装；运行需配置 Supadata API key 环境变量，Agent 直接发 HTTPS 调用，不引入额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频转录/字幕获取覆盖 YouTube、TikTok、Instagram、X、Facebook 及直链视频
- SKILL.md + references/ 渐进式披露，按需加载端点文档
- 一条 npx 命令安装，可指定 Agent 或全局安装
- 支持 prompt 或 JSON Schema 的视频结构化抽取

## 适用场景

- 让编码 Agent 在对话中直接抓取某视频的字幕
- 把任意网页转成干净 Markdown 供 Agent 阅读
- 用 JSON Schema 从视频内容抽取结构化字段

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: An agent skill that teaches your AI agent to use the Supadata API for video transcripts, social media metadata, web 
> L60: The skill follows the Agent Skills spec and uses progressive disclosure: `SKILL.md` is small and decision-oriented,
> L20: npx skills add supadata-ai/skills

## 星数曲线

```mermaid
xychart-beta
    title "supadata-ai/skills 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-14 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `c04ef91b78e0` · [字段定义](../../DATASET.md)*
