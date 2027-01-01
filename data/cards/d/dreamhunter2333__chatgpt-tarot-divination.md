# dreamhunter2333/chatgpt-tarot-divination

⭐ 1,070 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dreamhunter2333/chatgpt-tarot-divination) · [官网](https://divination.awsl.uk) · 个人维护 · 中文 README

**面向占卜爱好者：调用大模型对 26 门占卜术排盘结果做 AI 解读**

基于 React 前端 + FastAPI 后端的 AI 占卜排盘平台，覆盖紫微斗数、西方星盘、生辰八字、奇门遁甲、塔罗、六爻、人类图等 26 门占卜术：排盘在前端实时计算（如 iztro、lunar-javascript），解盘交由大模型流式输出，支持多轮追问、简繁英三语切换、四套主题与签文长图/海报分享。上游 API 原生兼容 OpenAI chat/responses 与 Anthropic messages 三种接口。提供 Vercel 部署、桌面客户端、Docker 与本地源码四种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 门占卜术的前端实时排盘与 AI 流式解盘
- 兼容 OpenAI /chat/completions、/responses 与 Anthropic /messages 三种接口协议
- 简/繁/英三语与四套主题，解盘风格三种可选
- 纯前端生成签文长图与 3:4 社交海报分享图

## 适用场景

- 排一个紫微斗数或八字命盘并让 AI 流式解读
- 抽塔罗牌后通过多轮追问深入解牌
- 部署到 Vercel 自建一个多术数占卜站点

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **融汇东西方 26 门传统与现代占卜术的 AI 占卜与精准排盘平台**
> L82:  - `chat`：OpenAI `/v1/chat/completions`
> L84:  - `messages`：Anthropic / Claude 兼容 `/v1/messages`

## 星数曲线

```mermaid
xychart-beta
    title "dreamhunter2333/chatgpt-tarot-divination 星数(近 20 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1023 --> 1074
    line [1027, 1028, 1031, 1034, 1036, 1038, 1041, 1044, 1048, 1049, 1052, 1053, 1057, 1059, 1060, 1061, 1064, 1067, 1070, 1070]
```

2026-12-12 1,027 → 2027-01-01 1,070（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `feb7659f892f` · [字段定义](../../DATASET.md)*
