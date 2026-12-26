# rockbenben/legend-talk

⭐ 63 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/rockbenben/legend-talk) · [官网](https://talk.newzone.top/) · 个人维护 · 中文 README

**与 161 位历史思想家进行多轮 AI 圆桌辩论的本地优先 Web 应用**

基于 React 的浏览器端应用，将 2–10 位预设思想家组成多轮圆桌讨论，每位按自身框架发言，主持人协调分歧并推进轮次；支持自动组队、手动选人、1 对 1 对话与随机开局。用户以主持人身份中途引导话题、给嘉宾分配任务、编辑重试或从任意消息分叉。数据存于本地 IndexedDB/localStorage，API key AES 加密，支持 18 种语言界面。需要用户自备 API key，部分供应商经默认公共 CORS 代理转发请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 161 位预设思想家、15 个领域，可即时创建自定义角色
- 多轮辩论机制：主持人调度、焦点卡引导、最多 10 轮自动暂停
- 24 个开箱即用的供应商 + 任意 OpenAI 兼容端点（含 LM Studio/Ollama/llama.cpp 一键起点）
- 本地优先存储、零 CDN、离线可用、18 种语言

## 适用场景

- 就一个问题组织多位思想家视角的圆桌辩论
- 与某位思想家 1 对 1 对话
- 用分享链接或深链接还原特定阵容与对话
- 在受限网络/离线环境下本地运行 AI 对话工具

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: Legend Talk convenes 2–10 historical or contemporary thinkers into a multi-round debate. Each thinker argues from t
> L41: - **Consult one mind** — go 1-on-1 with any of 161 thinkers, each reasoning through their own framework, not generi

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/legend-talk 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-27 62 → 2026-12-26 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8b6e01c202cb` · [字段定义](../../DATASET.md)*
