# dreamhunter2333/chatgpt-tarot-divination

⭐ 1,027 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dreamhunter2333/chatgpt-tarot-divination) · [官网](https://divination.app.awsl.uk/) · 个人维护 · 中文 README

**面向普通用户的 AI 塔罗/八字等占卜排盘平台**

前端 React + 后端 FastAPI 的占卜排盘 Web 应用，提供塔罗牌、紫微斗数、生辰八字、梅花易数、周公解梦等八门占卜术：传统术数部分由 iztro、lunar-javascript 等库完成排盘/起卦，解读文本由 LLM 流式生成，支持多轮追问。支持 Vercel 一键部署、桌面客户端、Docker 与本地源码四种运行方式，可生成签文长图分享。运行需自行配置 OpenAI 风格的 API Key。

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

- 八门占卜术：塔罗、紫微斗数、八字、起名、姓名五格、解梦、梅花易数、姻缘
- iztro/lunar-javascript 实时排盘 + LLM 流式解盘
- 兼容三种上游接口风格：OpenAI chat/responses 与 Anthropic messages
- 纯前端 Canvas 生成签文长图，支持桌面客户端下载

## 适用场景

- 我想抽塔罗牌并获得 AI 解读
- 排生辰八字或紫微斗数命盘并让 AI 逐宫解盘
- 给新生儿结合八字起名与姓名五格评分
- 解梦并生成可分享的签文长图

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **融合东方易理与西方塔罗的 AI 占卜与命理排盘平台**
> L25: |**塔罗牌占卜**|灵感提问快捷填入、`⌘/Ctrl + Enter` 快速起牌、AI 抽牌与深度解读|
> L38: - **多协议上游 API 支持**：原生兼容三种接口风格，支持服务端 `.env` 默认配置与前端「API 设置」自定义覆盖：


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e8e8994a096e` · [字段定义](../../DATASET.md)*
