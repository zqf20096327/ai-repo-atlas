# citedy/adclaw

⭐ 59 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/citedy/adclaw) · [官网](https://pypi.org/project/adclaw/) · 组织维护 · 中文 README

**给营销团队一套多智能体 AI 团队：内容、SEO、广告协作执行**

以 Python 包与 Docker 镜像分发的多智能体营销应用：每个 agent 拥有独立身份文件（SOUL.md）、LLM、技能与 cron 计划，通过 @tag 在 Telegram 中路由消息，由 Coordinator 自动分派任务，agent 间共享输出文件作为记忆。内置 120+ 技能、25 个 MCP 服务器与 52 个营销工具，支持 23 个 LLM 提供方 150+ 模型及自动回退链。连接 Telegram/Discord/钉钉/飞书/QQ 等渠道，提供 Web UI 与技能安全扫描（208 模式静态分析 + LLM 审计）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 人设 + @tag 路由 + Coordinator 任务委派
- 120+ 内置技能与 25 个 MCP 服务器（浏览器自动化、SEO、广告、多模态生成等）
- 23 个 LLM 提供方、150+ 模型，支持可配置的自动回退链
- 双记忆架构：ReMe（每 agent 文件记忆）+ AOM（共享向量记忆）

## 适用场景

- 用多 agent 团队生成 55 种语言的 SEO 文章与社交媒体内容
- 通过 Telegram 对话驱动 researcher/writer/SEO/ads 各 agent 协作
- 定时执行趋势监测与竞品分析任务

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L17: `pip install adclaw` — and you get a **multi-agent AI marketing team** with:
> L19: - **Multi-agent personas** — create specialized agents (researcher, writer, SEO, ads), each with its own identity (
> L27: - **23 LLM providers, 150+ models** — OpenAI, Anthropic, Gemini, DashScope, Alibaba, Xiaomi, Z.AI, xAI, Mistral, De

## 星数曲线

```mermaid
xychart-beta
    title "citedy/adclaw 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-27", "2027-01-02"]
    y-axis "stars" 53 --> 60
    line [54, 55, 56, 55, 57, 58, 59, 59]
```

2026-12-04 54 → 2027-01-02 59（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9dcf8cafcb41` · [字段定义](../../DATASET.md)*
